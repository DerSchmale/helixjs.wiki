
# Transformations

Now that we have a beautiful red sphere from the previous tutorial on the stage, we can start manipulating it. Every scene graph object (that includes model instances, cameras, lights) has the following properties describing its transformation:

- `position`: a `HX.Float4` object (properties: x, y, z) that gives the object its position in space
- `rotation`: a `HX.Quaternion` object describing the object's rotation. Quaternions scare many people because of the maths involved, but just consider them "rotation" objects instead. You probably won't need to deal with them in any other way. The `HX.Quaternion` class exposes functions to deal with the rotations through Euler angles, Tait-Bryan angles, or axis/angle combinations.
- `scale`: a `HX.Float4` object with scale values for each axis (x, y, z)

These properties are always relative to the parent object (in this case, the scene root), but you could create a `HX.SceneNode` or a `HX.Entity` object to group objects together. Refer to the [Scene Graph documentation](https://github.com/DerSchmale/helixjs/wiki/2.-The-Scene-Graph) for more information about this. So, how about we change an object's position? Continuing on from the previous tutorial, adapt `initScene` to contain the extra line:

```
function initScene()
{
    var material = new HX.BasicMaterial();
    material.color = 0xff0000;

    var primitive = new HX.SpherePrimitive(
    {
        radius:.25
    });
    var meshInstance = new HX.MeshInstance(primitive, material)
    var entity = new HX.Entity(meshInstance);
    entity.position.x = 0.5;
    scene.attach(entity);
};
```

And there it goes, it moves 0.5 to the right! You can get rid of that line now. Another way to update an object's transformation is by directly manipulating the matrix property. If you like your algebra, it's a powerful way to get things done.

*Note: I recommend using a familiar real-world unit for your project such as meters, centimeters, or the medieval unit of your choosing, rather than some arbitrary values that grew out of nowhere. If your models don't match a real scale, try scaling them. This way, you can more easily reason about values properly instead of finding magical numbers. When using lights, the intensities that will be required will depend on the scale used, and this will allow you to convert lighting sensibly between projects with possibly different scales.*

I guess you'll want to animate the thing a bit, too. There's two ways to go about it; one is quick and dirty, the other involves some more work but is highly recommended for larger projects and more complex behaviours.


# The update loop

The easiest way to animate the object in this case is by just using the update function. Ideally, this function would only be used to update things not related to the scene graph and entity model, but let's just do it this way for now. For example, replacing the `initScene` and `update` function with the following should do it:

```
// more dirty globals, but it's just for demonstrational purposes.
var entity;
var angle = 0;

function initScene()
{
    var material = new HX.BasicMaterial();
    material.color = 0xff0000;

    var primitive = new HX.SpherePrimitive(
    {
        radius:.25
    });
    var meshInstance = new HX.MeshInstance(primitive, material)
    entity = new HX.Entity(meshInstance);
    scene.attach(entity);
};

function update(dt)
{
	// animate
	angle += dt / 1000;
	entity.rotation.fromAxisAngle(HX.Float4.Z_AXIS, angle);
	
	// and render!
	renderer.render(camera, scene, dt);
};
```

And here we see an example of how to easily update the dreaded `rotation` Quaternion! Quaternion.fromAxisAngle updates the rotation so that the object is rotated around a given axis with the provided angle. You'll notice the use of update's `dt` parameter, which is the amount of milliseconds passed since the last update. Using this value allows us to update objects consistently with respect to real time in the face of inconsistent frame rates and other calamities.

*Note: Angles in Helix are always in radians, not degrees, because degrees are silly.*

# Components

For what we're doing, the following approach will seem like overkill, and I'd agree. However, once you'll want to do more than just rotate an object, you'll find that this approach is cleaner, more modular, more reusable, more shareable, more magical, more freedomfighterly, etc. etc. It involves components. I recommend checking out the [Entity/Component  documentation page](https://github.com/DerSchmale/helixjs/wiki/6.-The-Entity-Component-System), but in short: all 3D objects are entities, and all entities can have components assigned to them. Components are updated every frame and contain code to manipulate the entities they're assigned to without having to call any update methods manually.

To create the above animation (undo the changes done in the previous step), we need to create a class that extends Component. Notice the line `HX.Component.create(RotateComponent)` which is similar to the usual `Object.create` but takes care of some internals required for component management.

```
function RotateComponent()
{
    HX.Component.call(this);
    this._angle = 0;
    this._speed = 1.0;
}

HX.Component.create(RotateComponent);

RotateComponent.prototype.onAdded = function()
{
    // reset angle when added to an entity
    this._angle = 0;
}

RotateComponent.prototype.onUpdate = function(dt)
{
    this._angle += dt/1000.0 * this._speed;
    this.entity.rotation.fromAxisAngle(HX.Float4.Y_AXIS, angle);
}
```

So yes, this seems a bit ridiculous, but more interesting components can be created. You could create a single component that makes one object gravitate around another and then use that on multiple objects in the scene, creating a simple solar system simulation. Or, you could create a camera controller component and reuse that in several projects. In fact, Helix provides some simple ones:
- `HX.FloatController`: uses keyboard and mouse to navigate a scene. Free to move up/down, left/right and look around, always with a. Similar to a 6-degrees of freedom FPS control scheme.
- `HX.OrbitController`: Allow a camera to orbit around an object by using click/touch+drag controls.

Let's see what happens if we try the OrbitController. Simply add this to `initScene`:
```
camera.addComponent(new OrbitController());
```

Other uses for components are to add skinned animations (if the model has a skeleton) or provide AI agent behaviour (not supported by Helix, you'll have to code that yourself...).

