![Overview](http://impreszions.com/splinemeshbuilder/wiki/wiki1a.png)

This Wiki gives an overview on how to begin using the Rave Spline and Mesh Builder plugin.
You can also view these steps within the Unreal&reg; Engine in the [Example Project](http://impreszions.com/splinemeshbuilder/RaveSplineMeshBuilderExample.zip)

![Spline Templates](http://impreszions.com/splinemeshbuilder/wiki/SplineTemplates.png)

### SPLINE TEMPLATES

Choose from a set of preset spline templates
to quickly create your desired spline!

Works with the built-in Spline Component.

1. Add a Spline Component on an actor using the Add Component button.

2. Right click the spline and select Template under the Spline heading
on the context menu.

3. Choose your template and the parameters on the Spline Editor tab.



![Spline Editor](http://impreszions.com/splinemeshbuilder/wiki/wiki2.png)

### SPLINE EDITOR

The Spline Editor is a new tab included in this code plugin
that provide extra editing tools to modify any selected spline.

Editing tools can be access on both the spline's
context menu and the Spline Editor tab.

Terminology:
- Spline Point: This represents a point on the spline (white square).

- Segment: This represents the line/curve connecting two points.

- Spline: This represents the entire spline.

Some features provided include:
- Align Spline Points: This will align selected points in the selected axis.

- Rounded Corners: Splits a selected point into two points in an arc.

- Rounded Segments: Converts the selected segment to a rounded arc.

- Straighten Segment: This is your "go-to" command to fix most problems
regarding straight lines =) It sets the necessary
tangent values to create corners.

![Procedural Mesh Builder Actor](http://impreszions.com/splinemeshbuilder/wiki/wiki3.png)

### PROCEDURAL MESH BUILDER ACTOR

Procedural Mesh Builder Actor is the main actor that will be used
throughout to create meshes from splines.

1. Place a Procedural Mesh Builder Actor.
This can be found on the list of classes in the Modes tab of
the Unreal Editor (top left).

You can quickly search for it by typing Procedural
Mesh Builder Actor in the Search Classes textbox.

2. Add multiple splines using the Add Component button
on the actor details tab.

3. Add Mesh Source components and set its parameters
to generate the mesh object (please see
following examples)

4. You can export your creation into a Static Mesh UAsset
by clicking the Create Static Mesh button with the root
actor component selected in the details tab.

![Mesh Extrude](http://impreszions.com/splinemeshbuilder/wiki/wiki4.png)

### MESH EXTRUDE

Extrudes a shape along its forward axis.
This is normally used to create quick
and simple meshes.

1. Place a Procedural Mesh Builder Actor.

2. Add a Spline Component to define a shape.

3. Add a Mesh Extrude component.

4. Specify the shape and length on the Mesh
Extrude Component


![Mesh Path](http://impreszions.com/splinemeshbuilder/wiki/wiki5.png)

### MESH PATH

Extrudes a shape along a specified path.
This should be the most commonly used component
to shape a mesh.

1. Place a Procedural Mesh Builder Actor.

2. Add a Spline Component to define a shape.

3. Add a Mesh Path component.

4. Specify the shape and path splines on the Mesh Path
component details.

5. When the Mesh Path component is selected in
the actor's detail pane, it will display the following:

- Path Spline: This is shown as a green spline.

- Shape Spline: This is shown as a red spline at the
position along the path spline that matches the
original orientation.

![Using Mesh Path for Non-Path Like Objects](http://impreszions.com/splinemeshbuilder/wiki/wiki6a.png)

### USING MESH PATH FOR NON-PATH LIKE OBJECTS

Think outside the box! Some objects that do not look like it's along
a path can actually be constructed using path splines!

This mostly make use of a combination of splines that are closed
spline loops to create various results.

This should be the primary tool to create various mesh designs!

NOTE:
Generally, the component will try to align the shape
spline to fit on the path spline where the positive
axis values point in the same general direction if possible.

![Reusing Splines](http://impreszions.com/splinemeshbuilder/wiki/wiki7.png)

### REUSING SPLINES

Spline Components can be reused in multiple mesh sources.
Any update made to the spline will automatically update all
components that make use of that spline.

![Smooth Distance](http://impreszions.com/splinemeshbuilder/wiki/wiki8.png)

### SMOOTH DISTANCE

For mesh sources, a smooth distance setting can be used
to simulate smooth edges on the output mesh.

It is recommended to keep this value low, in the range
between 0.1 to 1.0, depending on the size of the mesh
for best results.

NOTE: This does not introduce proper vertices to properly
create curve surfaces but only simulates smoothness
by blending normals between vertices.

### SMOOTH DISTANCE vs ROUNDED CORNERS

Smooth distance is meant to only smoothen
sharp edges of an object.

For better curvature of a surface, it is better
to create a rounded corner or segment.

ADVANCED: For Mesh Extrudes, there is an advanced 
parameter that actually offsets the vertices for its caps, 
but it might introduce missing faces when the spline
intersects itself when a high offset is used.

![Sharp Corners](http://impreszions.com/splinemeshbuilder/wiki/wiki9a.png)

### SHARP CORNERS

Linear/sharp corners on Mesh Paths will create
diagonal corners.

![Sections](http://impreszions.com/splinemeshbuilder/wiki/wiki10.png)

### SECTIONS

Sections can be specified for most mesh sources. 
Each section can be set to use a different material
or inherit the base material.

When the static mesh is exported, the same 
material across all sections and components will be
combined to a single material slot/element in the
static mesh.


ADVANCED: For Mesh Path, the order of material
inheritance is as follows:

- Base Material is always applied first and will
always be overriden

- Shape Section Material is then applied.

- Path Section Material is applied IF its priority
is same or higher than the Shape Section Material.

![Mesh Path Caps](http://impreszions.com/splinemeshbuilder/wiki/wiki11.png)

### MESH PATH CAPS

The effects of the various cap settings for Mesh Paths are
displayed in the example.

Mesh cap settings are inherited for each individual section
if multiple sections are specified.

Caps are not added if it is detected that a cap is not
possible (i.e. closed loops, connected sections).


![Placement Along Spline Component](http://impreszions.com/splinemeshbuilder/wiki/wiki12.png)

### PLACEMENT ALONG SPLINE COMPONENT

This component can be used to position any child component's
transform to be relative to its specified spline.

1. Click Add Component in an actor's detail tab.

2. Select Placement Along Spline component to be added.

3. Specify the spline that it be used as reference.

4. The component's transform will be updated to be 
based on the spline.

![Mesh Repeater](http://impreszions.com/splinemeshbuilder/wiki/wiki13a.png)

### MESH REPEATER

Sometimes even copying and paste is a lot of work!
Mesh Repeater component takes another mesh source
component and duplicates it for a specified number
of times along a path spline.

Any updates to the original source component will
autommatically be updated on all repeated copies!

For basic uses, you can just specify the number
of copies to just 1. A common use of this is to
duplicate furniture parts like the legs on both sides.


### MESH GROUP

Should you need to combine multiple mesh sources
together to be repeated, you can make use of the
Mesh Group component and create all the related
mesh sources as its children.

You can then use that entire group as the source
for a Mesh Repeater component and all components
under the group will be repeated.

![Mesh Bender](http://impreszions.com/splinemeshbuilder/wiki/wiki14a.png)

### MESH BENDER

This component can be used to bend mesh sources following
a path spline.

Consider this using this to simulate real world creation of
certain objects like folding sheets of metal to a desired shape.

As the example above shows, the metal panel is created by
first creating a flat mesh with the desired contours and shape.
This is then followed by creating a Mesh Bender component.

Mesh Bender component can automatically create rounded
corners for sharp corners of a spline to simulate tension
when bending a real object like a piece of metal for instance.

You can also designate a portion of the source
mesh to be kept from repeating, allowing you
to bend and repeat portions of the mesh while
maintaining the start and ending portions intact.

This is useful to bending meshes such as pillars.

ADVANCED:
As of this version, the mesh generated from this component
is not optimized and can potentially create more vertices
than it is actually needed.

![Mesh Repeater vs Mesh Bender](http://impreszions.com/splinemeshbuilder/wiki/wiki15.png)

### MESH REPEATER vs MESH BENDER

Both Mesh Repeater and Mesh Bender has repeat
functionality. However, their results are not 
similar and are for different purposes.

Mesh Repeater only places and rotates the mesh
following the path. Common usage for this is
to place things like lamp posts and fences along a road.

Mesh Bender actually distorts the source mesh to 
conform to the path. Common usage for this
is to place like sidewalks, curbs and roads.

![Mesh Import](http://impreszions.com/splinemeshbuilder/wiki/wiki16.png)

### MESH IMPORT

This allows you to import a Static Mesh UAsset into the 
procedural mesh component.

You can then perform any modifiers (i.e.
Mesh Repeater, Mesh Bender) on it.

It can then be exported back out to a static mesh
UAsset. This can be an alternative to merge static 
meshes.

There is also an option to combine all the materials
from the source static mesh into a single material.


WARNING:
As of 4.15, the Procedrual Mesh Component only supports
1 UV coordinate.When importing, the following parameters
will NOT be imported:

- UV coordinates 2 to 8
- Vertex Colors


![Mesh Slicer](http://impreszions.com/splinemeshbuilder/wiki/wiki17.png)

### MESH SLICER (EXPERIMENTAL)

This component can slice a mesh source in the direction
of a spline.

Consider the path as the direction you move a knife across.


WARNING:
As of this version of the plugin, this is
still experimental. It works for simple spline shapes
(like sharp corners) but have not been fully tested
with more complex shapes.

![Optimization (Curve Angle Tolerance)](http://impreszions.com/splinemeshbuilder/wiki/wiki18a.png)

### OPTIMIZATION (CURVE ANGLE TOLERANCE)

For mesh sources (Mesh Extrude and Mesh Path), you can
set the curve angle tolerance under the optimization category.

This value controls the minimum angle that a spline needs
to curve to have a vertex placed at that position.

Reducing the angle tolerance creates smoother meshes
but introduces more vertices.

Increasing the angle tolerance creates more angular meshes
but with less vertices 

On the Procedural Mesh Builder Actor, you can add 
an offset to the curve angle tolerance value for all 
components under that actor.

Use this to quickly create lower poly versions
(LOD) to be exported.


![Optimization (Mesh Paths)](http://impreszions.com/splinemeshbuilder/wiki/wiki19a.png)

### OPTIMIZATION (MESH PATHS)

When using mesh paths that uses all 3D axis,
sharp corners might end up looking broken
due to mathematical errors.

There are several ways to fix these problems.

- Smooth Distance:
When a smooth distance is set for a Mesh Path,
vertices of the broken corners will be blended to create the
smoothing effect, which in result would fix the broken effect.

- "Single Axis Rotation" Segments:
Ensure that a point only varies from its previous point
by rotating only a single axis.

Best way to imagine this is to consider flying a plane
along the path. Upon reaching the corner, you either
turn left/right or fly upwards/downwards,
but not both simultaneously.

- Rounded Corners:
Rounding a corner will automatically create a smooth
gradual change to the vertices, thus reducing the
effect of broken corners.


![Complex Compositions](http://impreszions.com/splinemeshbuilder/wiki/wiki20a.png)

### COMPLEX COMPOSITIONS

By mixing all the components included,
you can build some rather complex meshes.

You can then export the completed mesh as a 
single static mesh UAsset to be used
anywhere else!

Check out the [Step-by-Step Guide](https://github.com/Impreszions/SplineMeshBuilder/wiki/Step-by-Step-Guide) to
begin creating your masterpiece!