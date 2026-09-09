While `ir::render::VertexRenderer` is a powerful vector drawing tool, there is only so much that can be practically achieved through point-by-point rendering. Drawing complex shapes quickly becomes tedious as every point needs to be calculated by the programmer and placed individually. For instance, drawing a shape as simple as a pencil requires this much code.

<img width="639" alt="VertexRenderer code wall" src="https://github.com/user-attachments/assets/be509d34-4063-43c4-8ad6-a8a51fed4c7c" />

The solutions to this problem are the `ir::render::Model` class and its `ir::render::ModelRenderer` service.

# The Model class

The class `ir::render::Model` stores data for VMF models—a file format used by Iridium to store vector graphics. Much in the same way a .fbx file encodes for sets of primitives that together form a 3D object, a .vmf file contains data about lines and triangles.

The class `ir::render::ModelRenderer` is a derivative of `ir::render::Shape` which can render data stored in a `ir::render::Model` instance. For instance, the above code can be reduced to this by simply storing the pencil's graphics data in a .vmf file.

```c++
#include "Iridium/state.hpp"
#include "rendering/model_renderer.hpp"

class EntryState : public ir::StateBase<EntryState> {
public:
    void onInitialize() {
        /// Tries to load file pencil.vmf in the resources\models folder
        /// This lookup should be done only once at init
        /// The returned Model is then owned by the ModelRenderer
        pencilVmf_.setModel(std::move(ir::render::Model::loadFromFile("pencil")));
    }
	
    void onUpdate() {
        /// Remember that a ModelRenderer is essentially a Shape
        pencilVmf_.setPosition(context_->mouseInput->getCursorPosition());
    }

    void onRender() {
        /// Render just as you would a rectangle
        pencilVmf_.render(*context_->vertexRenderer);
    }
		
private:
    ir::render::ModelRenderer pencilVmf_;
};
```

# The VMF editor

Because .vmf files are raw binary data, editing them by hand would be far too tedious. Instead, Iridium comes with a graphical editor for creating and editing VMF models.

<img width="1280" alt="VMF editor GUI" src="https://github.com/user-attachments/assets/4e99cc73-f93d-4bf8-9ff5-1abd47ca2114" />

###### (The editor itself is entirely coded with Iridium, also serving to demonstrate the engine's capabilities.)

1. The title bar contains tools for saving and loading .vmf files. The editor works in the `resources\models` folder, meaning no file moving required.
1. The color picker uses RGBA sliders. To the right appear the ten most recently used colors; click on them to reuse them.
1. The tool bar contains, for now, the three basic OpenGL primitive types: point, line, triangle. Future versions of the editor will come with additional tools for quickly placing more complex shapes.
1. The drawing area. VMF models are drawn on a pixel grid. A scale of 1 in a `ir::render::ModelRenderer` means that one unit on the editor's pixel grid corresponds to one screen pixel.