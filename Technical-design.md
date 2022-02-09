# Technical architecture
Want to peek under the hood of Hotham and see how it's working? Well come on in and get your hands dirty!

## Design philosophy
### TL;DR 😴 
In sum, Hotham aims to be **laser focussed** on the goal of being a high performance, easy to use game engine for standalone VR headsets. It is 

### Goals 🎯 
Hotham has a couple of high level goals, or "guiding lights". Sometimes they're in alignment, sometimes they contradict one another, but they generally take the following order of precedence:

1. Optimised for maximum possible performance on mobile VR headsets
1. Boring, simple to reason about
1. Easy to build simple VR applications quickly, possible to build complex things with more effort
1. Support the Rust ecosystem and open standards

### Non goals 🙅🏻 
In addition to these goals, Hotham also has several "non goals" - things that are not considered within the scope of the project:

1. Flexibile, ergonomic API
1. Device interoperability
1. PCVR support
1. Non-VR support
1. Non-Rust scripting language
1. Large, fully featured editor
1. Exotic, unique design
1. Extensibility, generalisability beyond core goals

## High level design 🗺️ 
At a high level, Hotham is just glue between OpenXR, Vulkan, the Rapier physics engine and the Oddio audio library, using `hecs`, an Entity Component System as its "central store of truth". In another lens, Hotham is essentially a "synchronisation" system between a simulation (eg. you game or application) and "the outside world", eg the headset display, user input, speakers, etc.

With this lens in mind, main loop of a Hotham application is as follows:

1. Collect state about **input** from the external (from the engine's point of view) environment, eg. user input, audio state, physics engine, etc. In Hotham we wrap up these interfaces to the external world in `Resource`s, though they all confusingly are named `Context`. Naming things is hard, and this will probably change.
1. With the external state in hand, update the state of the world `World`; that is, a database of `Entity`s representing all the live data inside the engine.
1. Execute the "game logic", a function that takes the current, updated state of the `World`, runs a simulation and then emits the new, updated state of the `World`.
1. Synchronise the updated `World` back to the external environment, eg. rendering engine, audio state, etc.

[[https://github.com/leetvr/hotham/blob/main/docs/hotham_sync_loop.png|alt=Hotham Sync Loop]]

## Tech stack :hammer:
### `ash`
#### Why?
We use `ash` because we believe that in order to achieve our goal of high performance and boring system design, it's easiest to use Vulkan directly. Vulkan has first class support on our target device (the Oculus Quest 2), and is a well designed, open standard.

#### Why not `x`?
Alternatives to `ash` would either be a safe, high level wrapper like `vulkano` or an even higher level api like `wgpu-rs`. We shy away from high level wrappers as they add extra abstraction between us and the raw hardware. This is doubly so for `wgpu`, which while a fantastic project, is less suited for the task of "high performance on this specific hardware".

In addition, the majority of Vulkan documentation/resources assume use of the C Vulkan API. As `ash` is almost a direct 1:1 mapping with the C API, it makes it much easier to take advantage of existing knowledge than having to translate this into a higher level Rust API.

### `hecs`
#### Why?
The Rust ecosystem has seen a flurry of development around 

#### Why not `x`?

### `openxr`
### `oddio`
### `nalgebra`
### `rapier`