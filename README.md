# A social profile in Rust

I’m building a page where visitors can find a creator’s work in one place. The creator can rearrange the page privately, preview it on a phone and publish when it looks right.

## What happens when a stream ends?

A featured card can disappear on its own. The regular cards stay in place, and visitors who open the page later see the current list even with browser scripts disabled.

Rust decides which cards are visible before it sends the page. This small example uses minutes since the start of a sample day.

```rust
fn visible(hidden: bool, start: u32, end: u32, minute: u32) -> bool {
    !hidden && (start..end).contains(&minute)
}

fn main() {
    assert!(!visible(false, 60, 90, 59));
    assert!(visible(false, 60, 90, 60));
    assert!(!visible(false, 60, 90, 90));
    assert!(!visible(true, 60, 90, 75));
}
```

## What else works

| Feature | Why it matters |
| --- | --- |
| Private preview | Try a new layout before visitors see it. |
| Revision checks | Two open drafts cannot silently overwrite one another. |
| Restore | Bring back the previous profile after a mistake. |
| Daily totals | Compare activity without creating a history for each visitor. |

## How I checked the rewrite

I compared the old and new pages with sample content, tried conflicting edits, and tested the exact minute a card changes visibility. I also rehearsed switching back to the previous version if a release check fails.
