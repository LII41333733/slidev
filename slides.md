---
theme: default
highlighter: shiki
transition: fade
title: Angular Lifecycle Hooks Deep Dive
info: |
  A visual walkthrough of Angular's lifecycle — including afterNextRender & afterRender.
---

# Angular Lifecycle Hooks

### From `constructor` ➜ `ngOnDestroy`

Learn how Angular builds, checks, renders, and tears down components —  
and when each hook fires.

---

## I. Creation Phase

```mermaid {scale: 0.5}
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#dd0031",          /* Angular red */
    "primaryTextColor": "#ffffff",
    "primaryBorderColor": "#c3002f",
    "lineColor": "#ffffff",             /* arrow color */
    "secondaryColor": "#2a2a2a",        /* background for secondary nodes */
    "tertiaryColor": "#424242",
    "edgeLabelBackground":"#333333",
    "nodeTextColor":"#ffffff",
    "fontSize":"14px",
    "fontFamily":"Segoe UI, Roboto, sans-serif"
  },
  "flowchart": {
    "curve": "linear",
    "nodeSpacing": 60,
    "rankSpacing": 80
  }
}}%%flowchart LR
A1[constructor] --> A2[ngOnChanges] --> A3[ngOnInit]
linkStyle default stroke:#ffffff,stroke-width:3px
```

- Component setup, dependency injection, input initialization

## II. Rendering Phase

```mermaid {scale: 0.5}
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#dd0031",          /* Angular red */
    "primaryTextColor": "#ffffff",
    "primaryBorderColor": "#c3002f",
    "lineColor": "#ffffff",             /* arrow color */
    "secondaryColor": "#2a2a2a",        /* background for secondary nodes */
    "tertiaryColor": "#424242",
    "edgeLabelBackground":"#333333",
    "nodeTextColor":"#ffffff",
    "fontSize":"14px",
    "fontFamily":"Segoe UI, Roboto, sans-serif"
  },
  "flowchart": {
    "curve": "linear",
    "nodeSpacing": 60,
    "rankSpacing": 80
  }
}}%%flowchart LR
B1[ngDoCheck] --> B2[ngAfterContentInit] --> B3[ngAfterContentChecked] --> B4[ngAfterViewInit] --> B5[ngAfterViewChecked]
linkStyle default stroke:#ffffff,stroke-width:3px
```

- Template & content initialization, DOM setup

## III. Render Loop & Destroy

```mermaid {scale: 0.5}
%%{init: {
  "theme": "base",
  "themeVariables": {
    "primaryColor": "#dd0031",          /* Angular red */
    "primaryTextColor": "#ffffff",
    "primaryBorderColor": "#c3002f",
    "lineColor": "#ffffff",             /* arrow color */
    "secondaryColor": "#2a2a2a",        /* background for secondary nodes */
    "tertiaryColor": "#424242",
    "edgeLabelBackground":"#333333",
    "nodeTextColor":"#ffffff",
    "fontSize":"14px",
    "fontFamily":"Segoe UI, Roboto, sans-serif"
  },
  "flowchart": {
    "curve": "linear",
    "nodeSpacing": 60,
    "rankSpacing": 80
  }
}}%%flowchart LR
C1[afterNextRender] --> C2[afterRender] --> C3[ngOnDestroy]
linkStyle default stroke:#ffffff,stroke-width:3px

```

- Continuous render cycles and cleanup

<!--
SPEAKER NOTES:
Here is Angular’s entire component lifecycle — from birth to cleanup.

It is divided into three phases, Creation, Rendering and Render Loop & Destory.

We'll cover the details of each in the next few slides.

-->

---

### Creation Phase

<div style="display: flex; justify-content: center;">

```mermaid {scale: 0.6}
%%{init: {"theme": "base", "themeVariables": {
"primaryColor": "#e9410e91", "primaryBorderColor": "#e9410e91",
"primaryTextColor": "#ffffff", "fontFamily": "Segoe UI, Roboto, sans-serif"
}}}%%
sequenceDiagram
participant P as ParentComponent
participant C as ChildComponent

Note over P: Component creation begins
P->>P: constructor
P->>P: ngOnChanges
P->>P: ngOnInit
P->>C: create child (constructor)
C->>C: ngOnChanges
C->>C: ngOnInit
Note over P,C: Both Parent and Child initialized
```

</div>

<!--
SPEAKER NOTES:

Here is a more granular view of the order showing the relationship between parent/child initialization and the lifecycle hooks.

First, is the Creation Phase — this is where Angular builds the component class, injects dependencies, and binds initial @Input() values.

- The ParentComponent is created first — Angular calls the constructor, but at this point, the inputs aren’t bound yet. This is only where dependency injection happens.
- Next, ngOnChanges fires when Angular assigns the initial values to the component’s @Input() properties.
- Then ngOnInit runs once, right after the first ngOnChanges. This is the perfect place for initialization logic — like fetching data, building forms, or setting up subscriptions.
- Once the parent completes initialization, Angular begins to create the child component, which follows the same steps — constructor → ngOnChanges → ngOnInit.

By the end of this phase, both the parent and child are fully instantiated and ready to render however the only component exists in memory. 

-->

---

### Rendering Phase

<div style="display: flex; justify-content: center;">

```mermaid {scale: 0.52}
%%{init: {"theme": "base", "themeVariables": {
"primaryColor": "#e9410e91", "primaryBorderColor": "#e9410e91",
"primaryTextColor": "#ffffff", "fontFamily": "Segoe UI, Roboto, sans-serif"
}}}%%
sequenceDiagram
participant P as ParentComponent
participant C as ChildComponent

Note over C: View and content hooks begin
C->>C: ngDoCheck
C->>C: ngAfterContentInit
C->>C: ngAfterContentChecked
C->>C: ngAfterViewInit
C->>C: ngAfterViewChecked
P->>P: ngAfterContentChecked
P->>P: ngAfterViewChecked
Note over P,C: Rendering complete
```

</div>

<!--
SPEAKER NOTES:

The Rendering Phase is where Angular’s change detection begins and the DOM is built.

- This phase begins with ngDoCheck, which runs on every change detection cycle.
- Next, ngAfterContentInit fires once projected content (via <ng-content>) has been inserted.
- After that, ngAfterContentChecked runs after every content check, allowing light reactions to projected content changes.
- Then Angular moves on to the component’s view hooks:
  - ngAfterViewInit runs once, after Angular initializes the component’s view and all child views. This is where it’s finally safe to interact with the DOM or your @ViewChild elements.
  - ngAfterViewChecked runs after every view check. It’s ideal for small adjustments or visual syncs, but not for heavy logic.

At the end of this phase, both parent and child views are fully rendered — the DOM is stable, and Angular’s first render is complete. This is the point where you can safely access the DOM, @ViewChild, or manipulate UI elements.

-->

---

### Render Loop & Destroy Phase

<div style="display: flex; justify-content: center;">

```mermaid {scale: 0.8}
%%{init: {"theme": "base", "themeVariables": {
"primaryColor": "#e9410e91", "primaryBorderColor": "#e9410e91",
"primaryTextColor": "#ffffff", "fontFamily": "Segoe UI, Roboto, sans-serif"
}}}%%
sequenceDiagram
participant P as ParentComponent
participant C as ChildComponent




Note over P,C: Continuous rendering cycle
P->>C: afterNextRender
P->>C: afterEveryRender
Note over P,C: Component teardown
P->>C: ngOnDestroy (child)
P->>P: ngOnDestroy (parent)
Note over P,C: Cleanup complete
```

</div>

<!--
SPEAKER NOTES:
The last phase is Render Loop and Destroy Phase — this is where Angular keeps running change detection, fires post-render callbacks, and eventually destroys the component.

- During the render loop, Angular may call afterNextRender, a modern hook that runs once after the next DOM paint. This is great for one-time post-render actions like measuring layouts or triggering entrance animations.
- Then we have afterEveryRender — which runs after every render cycle. It’s useful for lightweight UI tasks like auto-scrolling or syncing external visuals, but it should always stay performant.
- Eventually, the component is destroyed, and ngOnDestroy is called — first on the child component, then on the parent.

This is your opportunity to clean up tasks like unsubscribing from Observables, clearing intervals, detaching event listeners, and freeing up memory.

Now we'll quickly share some examples to help you know when it’s safe to run your logic and interact with the DOM.

-->

---

# constructor

- Runs on class instantiation.
- Used for **dependency injection**, initializing flags and default state setup.
- `@Input()` and DOM are unavailable.

```ts
constructor(private userService: UserService) {
  this.user = this.userService.getDefaultUser();
  this.isLoading = true;
}
```

<!-- SPEAKER NOTES:
The constructor runs as soon as the component class is created.
It’s ideal for dependency injection, setting defaults, or preparing flags — but you cannot access inputs or DOM here.
Keep logic minimal; avoid side effects.
-->

---

# ngOnInit

- Runs **once**, after first `ngOnChanges`.
- Safe to use `@Input()` values here.
- Best for initialization, data fetch, starting interval polling or subscriptions.

```ts
@Input() userId!: string;

ngOnInit() {
  this.fetchUserProfile(this.userId);
  this.initializeDashboard();
}
```

<!-- SPEAKER NOTES:
ngOnInit is the right place to perform initialization logic once inputs are available.
You can safely make service calls using @Input values, start timers, or subscribe to data streams here.
This is your one-time setup point for the component.
-->

---

# ngDoCheck

- Runs **every change detection cycle**.
- Use when Angular’s default detection misses something (deep mutations).
- Detect deep changes inside arrays/objects, track dirty states, or perform lightweight integrity checks.

```ts
private differ = this.iterableDiffers.find([]).create<string>();

ngDoCheck() {
  const changes = this.differ.diff(this.items);
  if (changes) {
    changes.forEachAddedItem(i => console.log('Added:', i.item));
    changes.forEachRemovedItem(i => console.log('Removed:', i.item));
  }
}
```

<!-- SPEAKER NOTES:
ngDoCheck fires on every change detection cycle. It’s perfect for tracking mutations Angular’s default system won’t detect.
Using IterableDiffers, you can check for additions/removals in lists and respond accordingly.
Keep it lightweight since this hook runs frequently.
-->

---

# ngAfterContentInit / ngAfterContentChecked

- Related to **content projection** (`<ng-content>`).
- Fires once after projected content is inserted, then on every check.

```ts
@ContentChildren('tab', { descendants: true, read: ElementRef })
tabs!: QueryList<ElementRef<HTMLButtonElement>>;

activeTabIndex = 0;

ngAfterContentInit() {
  this.highlightTab(this.activeTabIndex);
}

ngAfterContentChecked() {
  const tabCount = this.tabs.length;

  if (this.activeTabIndex >= tabCount) {
    this.activeTabIndex = Math.max(tabCount - 1, 0);
  }

  this.highlightTab(this.activeTabIndex);
}
```

<!-- SPEAKER NOTES:
These hooks handle projected content. ngAfterContentInit runs once when the content is ready.
ngAfterContentChecked fires on every subsequent check and can update properties or perform light DOM syncs.

In this example, @ContentChildren collects all elements projected as tabs (#tab). On ngAfterContentInit,
the component highlights the first tab. If tabs are added or removed by the parent, ngAfterContentChecked will detect the new length,
adjust activeTabIndex if necessary and rerun the highlightTab() to keep the UI visually correct.
-->

---

# ngAfterViewInit / ngAfterViewChecked

- Related to your **own view** (template + children).
- Safe to access `@ViewChild` DOM references.

```ts
@ViewChild('list') list!: ElementRef<HTMLUListElement>;
@ViewChildren('item') items!: QueryList<ElementRef<HTMLLIElement>>;

selectedIndex = 0;

ngAfterViewInit() {
  this.items.first.nativeElement.focus();
}

ngAfterViewChecked() {
  const el = this.items.get(this.selectedIndex)?.nativeElement;
  el?.scrollIntoView({ block: 'nearest', behavior: 'smooth' });
}
```
<!-- SPEAKER NOTES: 

These hooks deal with your own component’s view and DOM.
ngAfterViewInit is where you can safely access @ViewChild and manipulate the DOM or initialize third-party libraries.
ngAfterViewChecked runs frequently — only use it for small visual syncs, not heavy DOM updates.

This example shows a lightweight use of the view hooks for UI feedback. `ngAfterViewInit` focuses the first list item once the DOM exists. Later, when the component re-renders (e.g., user changes selection), `ngAfterViewChecked` runs again. It ensures the selected element stays visible by calling `scrollIntoView`. Such DOM reads or small scroll tweaks are perfect here—cheap and harmless. Avoid heavy calculations or re-renders in `ngAfterViewChecked`. 
-->

---

# afterNextRender (Angular v17+)

- Runs **once**, _after the next DOM render_.
- Great for layout reads, entrance animations, or initial scroll.

```ts
constructor() {
  afterNextRender(() => {
    const width = this.chartContainer.nativeElement.offsetWidth;
    const ctx = this.chartCanvas.nativeElement.getContext('2d');
    this.chart = new Chart(ctx!, { ...this.chartConfig, options: { responsive: true } });
  });
}
```

<!-- SPEAKER NOTES:
afterNextRender runs once after Angular finishes painting the next frame. That means the layout, CSS, and sizes are finalized and visible on screen.
This is ideal for initializing a Chart.js graph, a Mapbox map, or running entrance animations once the DOM is ready. 
Unlike ngAfterViewInit, it guarantees that rendering and paint have finished, so layout measurements are accurate. 
-->

---

# afterRender (every render)

- Runs **after every render** (change detection + paint).
- Ideal for _lightweight_ DOM updates like autoscroll or animations.

```ts
  @ViewChild("scrollArea") scrollArea!: ElementRef<HTMLDivElement>;
  messages = [{ id: 1, text: "Hello" }];

  constructor() {
    afterRender(() => {
      const el = this.scrollArea?.nativeElement;
      if (el) el.scrollTop = el.scrollHeight;
    });
  }

  add() {
    this.messages = [...this.messages, { id: Date.now(), text: "New message" }];
  }

```

<!-- SPEAKER NOTES:
afterRender executes after every render and DOM paint, making it great for lightweight post-update behavior.
A perfect use case is keeping a chat window scrolled to the bottom as new messages arrive — it ensures the DOM is up to date before scrolling.
Keep it efficient to avoid performance issues.
-->

---

# ngOnDestroy

- Called before Angular removes the component.
- Used to clean up resources.

```ts
ngOnDestroy() {
  this.sub?.unsubscribe();
  clearInterval(this.timer);
  this.chart?.destroy();
}
```

<!-- SPEAKER NOTES:
ngOnDestroy is your cleanup phase — it’s the last step before the component is removed.
Unsubscribe from observables, stop intervals, and destroy any third-party resources like Chart.js instances.
Clean up all resources to prevent memory leaks.
-->

---

# Creation Phase (Reference)

| Hook                     | When it fires                                        | Use when you need to…                                     | Can safely access                | Notes / Pitfalls                                              |
| ------------------------ | ---------------------------------------------------- | --------------------------------------------------------- | -------------------------------- | ------------------------------------------------------------- |
| **constructor**          | When the class is instantiated (before bindings)     | Inject services or initialize trivial values              | —                                | **Do not** access `@Input()` or DOM; keep it light.           |
| **ngOnChanges(changes)** | When an `@Input()` reference changes or is first set | Respond to parent input updates                           | `SimpleChanges` (old/new values) | Doesn’t detect _in-place mutations_ — use immutable data.     |
| **ngOnInit**             | Once, after the first `ngOnChanges`                  | Perform initialization that depends on inputs or services | `@Input()` values                | Ideal for one-time setup: data fetches, subscriptions, forms. |

```mermaid {scale: 0.9}
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "#dd0031", "primaryBorderColor": "#b00026",
  "primaryTextColor": "#ffffff", "fontFamily": "Segoe UI, Roboto, sans-serif"
}}}%%
sequenceDiagram
  participant P as 🧍 ParentComponent
  participant C as 👶 ChildComponent

  Note over P: Component creation begins
  P->>P: constructor
  P->>P: ngOnChanges
  P->>P: ngOnInit
  P->>C: create child (constructor)
  C->>C: ngOnChanges
  C->>C: ngOnInit
  Note over P,C: Both Parent and Child initialized
```

---

# Rendering Phase (Reference)

| Hook                      | When it fires                                | Use when you need to…                                | Can safely access       | Notes / Pitfalls                   |
| ------------------------- | -------------------------------------------- | ---------------------------------------------------- | ----------------------- | ---------------------------------- |
| **ngDoCheck**             | Every change-detection cycle                 | Detect **deep mutations** or perform custom checks   | Inputs, component state | Keep light; runs often.            |
| **ngAfterContentInit**    | Once, after `<ng-content>` is projected      | Work with projected content                          | `@ContentChild(ren)`    | Runs before view hooks.            |
| **ngAfterContentChecked** | After every projected-content check          | React to projected content changes                   | `@ContentChild(ren)`    | Avoid heavy updates.               |
| **ngAfterViewInit**       | Once, after the view and children initialize | Access DOM, `@ViewChild`, or initialize UI libraries | DOM, `@ViewChild`       | Safe for measurements and focus.   |
| **ngAfterViewChecked**    | After every view check                       | Make lightweight post-view adjustments               | DOM, `@ViewChild`       | Frequent; don’t mutate bound data. |

```mermaid {scale: 0.9}
%%{init: {"theme": "base", "themeVariables": {
  "primaryColor": "#2563eb", "primaryBorderColor": "#1e40af",
  "primaryTextColor": "#ffffff", "fontFamily": "Segoe UI, Roboto, sans-serif"
}}}%%
sequenceDiagram
  participant P as 🧍 ParentComponent
  participant C as 👶 ChildComponent

  Note over C: View and content hooks begin
  C->>C: ngDoCheck
  C->>C: ngAfterContentInit
  C->>C: ngAfterContentChecked
  C->>C: ngAfterViewInit
  C->>C: ngAfterViewChecked
  P->>P: ngAfterContentChecked
  P->>P: ngAfterViewChecked
  Note over P,C: Rendering complete
```

---

# Render Loop & Destroy Phase (Reference)

| Hook                          | When it fires                         | Use when you need to…                                        | Can safely access | Notes / Pitfalls                       |
| ----------------------------- | ------------------------------------- | ------------------------------------------------------------ | ----------------- | -------------------------------------- |
| **afterNextRender(callback)** | Once, right after the next DOM render | Perform one-time post-paint tasks (animations, measurements) | DOM               | Runs once, post-render.                |
| **afterRender(callback)**     | After each render (post-CD)           | Handle repeat post-paint tasks like auto-scroll              | DOM               | Keep callbacks cheap; runs frequently. |
| **ngOnDestroy**               | Just before component teardown        | Cleanup: unsubscribe, clear timers, remove listeners         | —                 | Always clean up to prevent leaks.      |