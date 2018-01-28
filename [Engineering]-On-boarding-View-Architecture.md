We want to reuse the same on-boarding template view controller for all views in the on-boarding flow. This helps save engineering effort, making it easy to maintain down the line.

Here's how Spycodes' in-house on-boarding view is built. We define the entire flow as an SCPageViewFlow, with each entry defined as an SCPageViewFlowEntry.

- We build a wrapper container (see `Spycodes/View Controllers/Page/SCPageViewFlowContainerViewController.swift`) around a page view controller, which we use our own custom wrapper class `Spycodes/View Controllers/Page/SCPageViewFlowViewController.swift`). The wrapper container is to take advantage of existing modal presentation logic from `Spycodes/View Controllers/Base/SCModalViewController.swift`.

- An `SCPageViewFlowViewController` manages the logic of how the `SCPageViewFlowEntry`s are hooked up in relation to each other.

- We define an `SCPageViewFlows` object that stores the data-side of the page view flows. Each `SCPageViewFlowViewController` contains a page view flow manager that stores this data (see `Spycodes/Managers/SCPageViewFlowManager.swift`) for the logic on how to manage the page view flow data.

- Each `SCPageViewFlowEntryViewController` contains an index to allow it to atomically know its position with respect to the other entries

- The initial page view flow entry view controller is assigned an index of 0. Now, we use the page view flow manager to see if we can generate the next/previous page view flow entries based on the user's swipe direction. If the manager can return a valid page view flow, then we can safely create a new page view flow entry view controller and populate it with the respective data.