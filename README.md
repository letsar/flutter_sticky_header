# flutter_sticky_header

![Two lists with sticky headers, above the content and on its side][banner]

[![Pub version](https://img.shields.io/pub/v/flutter_sticky_header?color=2A9D8F)][pub] [![Likes](https://img.shields.io/pub/likes/flutter_sticky_header?color=2A9D8F)][pub] [![Downloads](https://img.shields.io/pub/dm/flutter_sticky_header?color=2A9D8F)][pub] [![Sponsor](https://img.shields.io/badge/sponsor-%E2%9D%A4-E76F51)][sponsor]

**Sticky headers for your slivers.** The header stays visible while its content scrolls, then leaves with it.

- **Anywhere**: above the content, on its side, or at the end for chats and footers.
- **Any content**: a list, a grid, or any other sliver, even another sticky header.
- **Reactive**: rebuild the header as it scrolls away, or be notified when it gets pinned.
- **In any direction**, and below app bars.

## Installation

```shell
flutter pub add flutter_sticky_header
```

## Quick start

Put one `SliverStickyHeader` per section in a `CustomScrollView`:

```dart
CustomScrollView(
  slivers: [
    for (final section in sections)
      SliverStickyHeader(
        header: Container(
          height: 48,
          color: Colors.teal,
          padding: const EdgeInsets.symmetric(horizontal: 16),
          alignment: Alignment.centerLeft,
          child: Text(section.title),
        ),
        sliver: SliverList.builder(
          itemCount: section.items.length,
          itemBuilder: (context, index) =>
              ListTile(title: Text(section.items[index])),
        ),
      ),
  ],
)
```

## Do you need this package?

For a simple header above its content, Flutter is enough: put a `PinnedHeaderSliver` and your sliver in a `SliverMainAxisGroup`.

```dart
SliverMainAxisGroup(
  slivers: [
    const PinnedHeaderSliver(child: Text('Header')),
    SliverList.list(children: const [Text('Content')]),
  ],
)
```

Use this package when you need more than that:

| You want | Use |
| --- | --- |
| A header on the side of its content | `overlapsContent` |
| A header that changes as it scrolls away | `SliverStickyHeader.builder` |
| To know which header is pinned | `onStateChanged` |
| To scroll back to the start of the current section | `StickyHeaderController` |
| Date headers in a chat, or sticky footers | `stickToEnd` |

## Recipes

### Header on the side

With `overlapsContent`, the header is drawn over the content. Leave some room for it:

```dart
SliverStickyHeader(
  overlapsContent: true,
  header: const Align(
    alignment: Alignment.centerLeft,
    child: Padding(
      padding: EdgeInsets.all(8),
      child: CircleAvatar(child: Text('A')),
    ),
  ),
  sliver: SliverPadding(
    padding: const EdgeInsets.only(left: 60),
    sliver: SliverList.list(
      children: const [Text('Ada'), Text('Alan'), Text('Annie')],
    ),
  ),
)
```

### Header that changes as it scrolls

The builder receives a state with `isPinned` and `scrollPercentage`, which goes from 0 to 1 while the header leaves the screen. Keep the height of the header constant.

```dart
SliverStickyHeader.builder(
  builder: (context, state) => Container(
    height: 48,
    color: (state.isPinned ? Colors.orange : Colors.teal)
        .withValues(alpha: 1 - state.scrollPercentage),
    alignment: Alignment.center,
    child: const Text('Header'),
  ),
  sliver: SliverList.list(children: const [Text('Content')]),
)
```

### Know which header is pinned

`onStateChanged` is called after the frame, so you can call `setState` from it:

```dart
SliverStickyHeader(
  header: const Text('Header'),
  sliver: SliverList.list(children: const [Text('Content')]),
  onStateChanged: (state) {
    if (state.isPinned && state.scrollPercentage < 1) {
      setState(() => currentSection = index);
    }
  },
)
```

It is called on every frame while the header is being pushed out, so keep it light.

### Scroll back to the start of the section

A `StickyHeaderController` gives the scroll offset of the section whose header is pinned. Pass the same one to all your headers, or wrap them in a `DefaultStickyHeaderController`:

```dart
FloatingActionButton(
  onPressed: () => scrollController.animateTo(
    stickyHeaderController.stickyHeaderScrollOffset,
    duration: const Duration(milliseconds: 300),
    curve: Curves.easeOut,
  ),
)
```

### Date headers in a chat, or sticky footers

With `stickToEnd`, the header is placed after its content and sticks to the end of the viewport. In a reversed list, that is the top:

```dart
CustomScrollView(
  reverse: true,
  slivers: [
    SliverStickyHeader(
      stickToEnd: true,
      header: const Text('Today'),
      sliver: SliverList.list(children: const [Text('Hello!')]),
    ),
  ],
)
```

In a list that is not reversed, you get a sticky footer. The slivers before the `center` of a `CustomScrollView` grow upward, so they behave like a reversed list.

Do not nest two sticky headers that both use `stickToEnd`: they would be pinned at the same place. Mixing both modes works.

## Parameters

| Parameter | Default | What it does |
| --- | --- | --- |
| `header` | | The widget that sticks. |
| `sliver` | | The content of the section. |
| `sticky` | `true` | Whether the header sticks at all. |
| `overlapsContent` | `false` | Draws the header over the content. |
| `stickToEnd` | `false` | Places the header after the content and sticks it to the end. |
| `controller` | none | Gives the scroll offset of the current section. |
| `onStateChanged` | none | Called when the header is pinned or pushed out. |

See the [API reference][api] and the [example app][example], which has a page for each case.

## Support this package

I'm [Romain](https://github.com/letsar), and I maintain this package in my free time. If it saves time for you or your company, you can [sponsor me on GitHub][sponsor] or [buy me a coffee][coffee]. It gives me more time to answer issues, review pull requests and keep up with new Flutter versions.

You may also like my other packages: [flutter_slidable](https://pub.dev/packages/flutter_slidable) (swipe actions for list items), [flutter_staggered_grid_view](https://pub.dev/packages/flutter_staggered_grid_view) (masonry, quilted and other grids), [gap](https://pub.dev/packages/gap) (space between widgets), [overflow_view](https://pub.dev/packages/overflow_view) (show what fits, count the rest).

## Contributing

Found a bug or missing a feature? [Open an issue][issues]. [Pull requests][pulls] are welcome too. The [changelog][changelog] lists what is new in each version.

Thanks to [slightfoot](https://github.com/slightfoot), whose [flutter_sticky_headers](https://github.com/slightfoot/flutter_sticky_headers) inspired this sliver version.

<!-- Links -->
[banner]: https://raw.githubusercontent.com/letsar/flutter_sticky_header/assets/banner.gif
[pub]: https://pub.dev/packages/flutter_sticky_header
[api]: https://pub.dev/documentation/flutter_sticky_header/latest/
[example]: https://github.com/letsar/flutter_sticky_header/tree/master/example
[changelog]: https://github.com/letsar/flutter_sticky_header/blob/master/CHANGELOG.md
[issues]: https://github.com/letsar/flutter_sticky_header/issues
[pulls]: https://github.com/letsar/flutter_sticky_header/pulls
[sponsor]: https://github.com/sponsors/letsar
[coffee]: https://www.buymeacoffee.com/romainrastel
