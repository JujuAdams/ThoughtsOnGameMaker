# GameMaker Technique 8 - Destructors

I was unsatisfied by the over-complex solution for [destructors](technique-8-destructors-legacy.md) in GameMaker. I had an opportunity recently in commercial work to revisit the topic and I'm happy to say I found a solution that I'm more comfortable with.

For the uninitiated, a "destructor" is a callback that is executed when a struct is garbage collected. Destructors are an important tool to bridge the gap between automatically managed memory (structs and arrays) and user-managed memory (surfaces, buffers, grids, and so on). GameMaker will cheerfully clean up a struct without cleaning up any of the resources that the struct holds, leading to memory leaks. Memory leaks are often fatal for a program.

We cannot build a true destructor in GML as it not a feature of the language. Instead, we need to build systems that emulate destructors. We can write this emulation by checking when a struct has been destroyed by the garbage collector and then execute a callback in response to this. We do this with "weak references". We use `weak_ref_create()` to create a weak reference for a target struct (or instance). `weak_ref_alive()` should then be called frequently to determine if the target has been unalived by the garbage collector.

Whilst the principle is straight-forward, implementation questions remain. One question is how to continuously check weak references without burdening the game with masses of unnecessary repeated checks. Firstly, checking every destructor every frame is excessive. We should check every once in a while, perhaps once a second. The sheer number of references is a related concern. Games with perhaps thousands of destructors will encounter slowdown eventually if we are careless.

The obvious solution for this first question is to lean into GameMaker's native "time source" feature. This feature allow us to run some code every now and again without needing to manage the timer or the iteration process ourselves. Whilst this is exactly what we want, real world testing has shown that spinning one time source for every struct that needs tracking causes horrible slowdown in the engine. Fortunately, it's easy work around this problem by building our own update implementation inside one shared time source.

The second question, one that is obvious by reading my previous attempt, is how to make it clear which structs owns what data. Once the target struct has been garbage collected, the destructor needs to know what resources it can access. The destructor cannot access the target struct directly as doing so would prevent the target from being garbage collected to begin with. Tracking where data is stored is hard enough but adding layers of indirection and making use of the kind of "clever" tricks I have tried in the past makes understanding code all that much harder.

The second question requires a compromise. The destructor has to contain the necessary and sufficient data to operate. When the target (or indeed any other part of the codebase) needs to access this data then it must **always** go through the destructor and should **never** create a permanent reference to any data that the destructor holds onto. This goes against the grain of much established GameMaker practice where simplicity and flat structures are preferred. Storing data within nested structures makes code harder to read, harder to debug, and (in GameMaker) slower to run. Nevertheless, we need to separate our data such that information essential for the destructor is stored in the destructor and only the destructor, and other data is stored in the target struct.

One thing to consider is what happens if we make lots of destructors all in the same step. Without adjustment, all of those destructors will execute their checking code at exactly the same time in the future. The simplest way to work around this is to spread out update methods such that they start at different times. This will spread out the load and avoid any one frame having too many weak reference checks.

Here's what the `Destructor()` constructor function looks like:

```gml
/// Constructor. Creates a struct that can be used to execute code when a target, termed the
/// `watchScope`, falls out of scope and is garbage collected. The watch scope can be a struct or
/// an object instance. When the watch scope is garbage collected, a method stored in the
/// `.callback` variable will be executed. `.callback` is *not* set automatically and you will
/// need to set this variable yourself. You may manually trigger the destructor at any time by
/// calling `.Terminate()` on the destructor.
/// 
/// N.B. The destructor struct itself should contain references to any resources that need to be
///      destroyed/freed. The destructor must not contain any references to the target otherwise
///      the target will never be garbage collected.
/// 
/// N.B. This function calls `irandom()`.
/// 
/// Suggested use:
/// 
///     destructor = new Destructor();
///     with(destructor)
///     {
///         grid = ds_grid_create(10, 10);
///         
///         callback = function()
///         {
///             ds_grid_destroy(surface);
///         }
///     }
/// 
/// @param [watchScope=self]

#macro DESTRUCTOR_PERIOD  60 //steps

function Destructor(_watchScope = other) constructor
{
    callback = undefined;
    __watchScope = weak_ref_create(_watchScope);
    
    //Add an update function to execute some random time from now and that will repeat every n-steps
    //as set by `DESTRUCTOR_PERIOD`
    array_push(_updateArray[irandom(DESTRUCTOR_PERIOD-1)], function()
    {
        if (weak_ref_alive(__watchScope)) return true;
        if (is_callable(callback)) callback();
        return false;
    });
    
    //Public method that immediates triggers the destructor
    static Terminate = function()
    {
        if (is_callable(callback)) callback();
        callback = undefined;
        __watchScope = undefined;
    }
    
    //Some wizardry to set up an automatic update system
    static _updateArray = (function()
    {
        with({})
        {
            __index = 0;
            __updateArray = array_create_ext(DESTRUCTOR_PERIOD, function() { return []; });
            
            time_source_start(time_source_create(time_source_global, 1, time_source_units_frames, function()
            {
                __index = (__index + 1) mod DESTRUCTOR_PERIOD;
                var _array = __updateArray[__index];
                var _i = 0;
                repeat(array_length(_array))
                {
                    if (_array[_i]())
                    {
                        ++_i;
                    }
                    else
                    {
                        array_delete(_array, _i, 1);
                    }
                }
            },
            [], -1));
            
            return __updateArray;
        }
    })();
}
```

And here's an example of use showing how the `Destructor` constructor can be used to safely manage a surface. Note that the target (the struct built by `SafeSurface()`) holds a reference to the destructor but not the other way round. It's not essential that the target holds a reference to the destructor but it is going to be typical to do so.

```gml
/// Constructor. Creates a struct that manages a surface. The surface's width and height must be
/// specified when creating the struct. If the struct falls out of scope and is garbage collected,
/// the surface will be automatically freed ensuring that no memory leaks occur. To obtain the
/// native GameMaker surface stored inside this struct, call the `GetSurface()` method. If you'd
/// like to immediately destroy the surface, please call the `.Destroy()` method. Note that after
/// calling `.Destroy()`, a further call to `.GetSurface()` will cause an error to occur.

function SafeSurface(_width, _height) constructor
{
    width  = _width;
    height = _height;
    
    //Create a destructor to hold our surface
    __destructor = new Destructor();
    with(__destructor)
    {
        //Only the destructor is allowed to know about the surface!
        surface = -1;
        
        callback = function()
        {
            //Clean up the surface when the target (a `SafeSurface` struct) is garbage collected
            if (surface_exists(surface))
            {
                surface_free(surface);
                surface = -1;
            }
        }
    }
    
    static Destroy = function()
    {
        //Terminate the destructor and then unassign it to prevent the surface being recreated
        __destructor.Terminate();
        __destructor = undefined;
    }
    
    //Returns the surface, creating a new surface if necessary. An `initMethod` must be provided.
    //This method will be called if the surface needs to be created/recreated
    static GetSurface = function(_initMethod)
    {
        //We access the surface via the destructor struct
        if (not surface_exists(__destructor.surface))
        {
            __destructor.surface = surface_create(width, height);
            surface_set_target(__destructor.surface);
            _initMethod();
            surface_reset_target();
        }
        
        return __destructor.surface;
    }
}
```
