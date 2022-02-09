# Technical architecture
Want to peek under the hood of Hotham and see how it's working? Well come on in and get your hands dirty!

## Design philosophy
### Goals
Hotham has a couple of high level goals, or "guiding lights". Sometimes they're in alignment, sometimes they contradict one another, but they generally take the following order of precedence:

1. Optimised for maximum possible performance on mobile VR headsets
1. Easy to build simple things quickly, possible to build complex things with more effort
1. Support the Rust ecosystem and open standards
1. Boring, easy to reason about

### Non goals
In addition to these goals, Hotham also has several "non goals" - things that are not considered within the scope of the project:

1. Flexibile, ergonomic API
1. Device interoperability
1. PCVR support
1. Non-VR support
1. Non-Rust scripting language
1. Large, fully featured editor
1. Exotic, unique design

## High level design
[[https://github.com/leetvr/hotham/blob/main/docs/hotham_sync_loop.png|alt=Hotham Sync Loop]]

## Tech stack
### `ash`
### `hecs`
### `openxr`
### `oddio`
### `nalgebra`
### `rapier`