
> Turning from one settings page to the next no longer locks up the line

Fixed
- Choosing **NEXT** or **BACK** in the Exit field of a settings page locked up
  the Sysop's line until it was hung up. 1.0, 1.1.1 and 1.1.2 have this
  fault. The page now closes the way SAVE does, is saved, and the other page
  opens.
- If the line drops while a settings page is open, nothing on that page is
  saved. Before, a page that was only half filled in could be.

Nothing else has changed. Your settings and data stay as they are.

