# Vertex renderer
Iridium's drawing engine is the `ir::render::VertexRenderer` subsystem. It allows you to draw anything, from simple rectangles to complex vector art, using nothing but vector coordinates.

At its core, the vertex renderer is a simple abstraction of `sf::VertexArray` which hides all transformation utilities, letting users compute vertex placement themselves in their drawable classes.

# Shapes
While users can virtually give any class a render method, Iridium provides a few basic graphics utilities, under the form of the `ir::render::Shape` abstract class. It provides a framework for handling transformations (translation, rotation, scaling, etc.), as well as the function:

```c++
virtual void render(ir::render::VertexRenderer& renderer) const = 0;
```

Any class can be derived from `ir::render::Shape` to benefit from these utilities. Furthermore, derived classes for certain basic geometrical shapes (rectangles, circles, and textured quads) are available in the `ir::render` namespace.

# Example

The following code describes a class which draws a diamond on-screen.
```c++
#include "rendering/vertex_renderer.hpp"

class MyDrawable : public ir::render::Shape {
public:
    inline void render(ir::render::VertexRenderer& renderer) const {
        /// Clears renderer buffer
        renderer.reset(sf::PrimitiveType::LineStrip);

        /// Add points to renderer buffer
        renderer.addPoint(position_ + ir::Vector { -50.f, 0.f }, color_); ///< position_ and color_ are native ir::render::Shape properties
        renderer.addPoint(position_ + ir::Vector { 0.f, 50.f }, color_);
        renderer.addPoint(position_ + ir::Vector { 50.f, 0.f }, color_);
        renderer.addPoint(position_ + ir::Vector { 0.f, -50.f }, color_);
        renderer.addPoint(position_ + ir::Vector { -50.f, 0.f }, color_); ///< Always close shapes if drawing lines!

        /// Flush renderer buffer to screen
        renderer.flush();
    }
};
```

Then, drawing an instance of `MyDrawable` is as simple as doing this in your state machine:
```c++
MyDrawable obj;
obj.setPosition(ir::Vector { 100.f, 100.f }) ///< Sets a few properties
   .setColor(sf::Color::Cyan); ///< Method cascading is available for ir::render::Shape mutators
obj.render(*context_->vertexRenderer);
```
<img width="1280" alt="Result of the above code" src="https://github.com/user-attachments/assets/21d10d62-7d56-4fa5-b9e5-545e884a9371" />

# Further reading
- [VMF models](https://github.com/527-prizmatic/Iridium/wiki/VMF-models)