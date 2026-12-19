# Oracle APEX Interactive Report – Top Horizontal Scrollbar

**Author:** Swapnesh Sahoo  
**Date:** December 18, 2026  
**Platform:** Oracle APEX (tested on oracleapex.com)

## Overview
When an Oracle APEX Interactive Report has many columns, users normally have to scroll to the very bottom of the page to reach the horizontal scrollbar. This lightweight CSS snippet adds a horizontal scrollbar directly at the top header area so users can scroll sideways immediately.

## How to Implement
1. Open your Interactive Report page in **Page Designer**.
2. Select the **Page** node (top of the Rendering tree).
3. Scroll to **CSS → Inline**.
4. Paste the contents of `top-scrollbar.css` into the Inline CSS box.
5. Save and run the page.

## Files Included
- `top-scrollbar.css` – Pure CSS targeting the fixed header wrapper classes.

## Use Case & Value
Improves UX across wide enterprise reports (e.g., order logs, dealer lists, and financial summaries) without modifying backend SQL queries, plugins, or standard APEX report behavior.
