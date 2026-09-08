# Game states

Serving as the interface between the engine and your project, Iridium's state machine is roughly analogous to Unity's scene system. A first game state, `EntryState`, is provided in the `Iridium/include/Project/states` folder, and you may create as many as you want. A bare-bones game state looks like this:

```c++
class MyState: public ir::StateBase<MyState> {
public:
    void onInitialize() {} // Runs once upon entering state
    void onReceiveEvent(const sf::Event& event) {} // Runs every frame, once for each polled sf::Event (see SFML documentation)
    void onUpdate() {} // Runs every frame once after onReceiveEvent
    void onRender() {} // Runs every frame once after onUpdate
    void onEnd() {} // Runs once upon exiting state
private:
    // Declare objects and subsystems here
};
```

Game states also contain a few handy tools for communicating with the rest of the engine:
* **`void meta_load<U>()`** — Requests the loading of a specific state at the end of the current frame.
* **`void meta_exit()`** — Requests program termination at the end of the current frame.
* **`context_`** — A pointer to an active instance of the `ApplicationContext` class.

# Application context

This structure, accessible from every game state, contains pointers to Iridium's various subsystems.
* **`appWindow`** — Instance of `ir::ApplicationWindow`. Enables window management.
* **`gameClock`** — Instance of `ir::GameClock`. Enables timekeeping. Contains `getDeltaTime()`.
* **`mouseInput`** — Instance of `ir::input::Mouse`. Reads mouse input, such as button clicks and window-relative cursor position.
* **`vertexRenderer`** — Instance of `ir::render::VertexRenderer`. Enables vector rendering. All rendering functions should go through this.
* **`assetManager`** — Instance of `ir::AssetManager`. Takes care of all your resource needs, be it textures or sounds (future versions will also let it handle VMFs).
* **`soundManager`** — Instance of `ir::soundManager`. Used to play sounds and music.

# Example

The following code demonstrates how to render a circle as mouse cursor:
```c++
#include "state.hpp"
#include "rendering/circle.hpp"

class MyState : public ir::StateBase<MyState> {
public:
    void onInitialize() {
        context_->appWindow->enableMouseCursor(false);
        circle_ = std::make_unique<ir::render::Circle>();
        if (circle_) {
            circle_->setMode(ir::render::Mode::WIREFRAME); ///< Choose between outlines (wireframe) or surfaces (solid)
            circle_->setRadius(10.f);
            circle_->setColor(sf::Color { 128u, 255u, 255u }); ///< These functions use sf::Color for now, implementations for ir::RGBColor and ir::HSLColor coming soon
        }
    }

    void onReceiveEvent(const sf::Event& event) { }

    void onUpdate() {
        if (circle_) {
            circle_->setPosition(context_->mouseInput->getCursorPosition());
        }
    }

    void onRender() {
        if (circle_) {
            /// You always pass the renderer to shapes--not the other way around.
            circle_->render(*context_->vertexRenderer);
        }
    }
		
    void onEnd() {
        /// Note that states are not destroyed when unloaded, so you should always destroy resources manually for now.
        /// (This may come in future versions.)
        circle_.reset();
    }

private:
    /// I heavily recommend the use of unique pointers for simplifying memory management.
    std::unique_ptr<ir::render::Circle> circle_;
};
```