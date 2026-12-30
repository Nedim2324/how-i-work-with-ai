# Example: a bug from finding to fix

The app: guests at a food truck festival order on their phone. This happened on 29 and 30 December 2026.

## 1. I found it

I tried the test website on my phone. On the menu, a tap on the picture, the description or the price of a dish did nothing. Only the name and the small plus opened the dish.

## 2. It became an issue

Claude wrote down the problem and what should happen instead:

- A tap anywhere on a dish opens it.
- The plus still works.
- A sold out dish opens too, but cannot be added.
- The look does not change.

## 3. A test that fails first

Claude wrote a browser test. It taps six places on a normal dish and on a sold out dish, on a phone size and a tablet size. Before the fix, the test failed.

The older tests did not find the bug. They opened a dish only with the plus, and the plus worked. No test tapped on the picture, the description or the price.

## 4. The fix

Only the name of the dish was a link. Claude made this link cover the whole dish. The fix is a few lines of CSS.

## 5. The proof

- The new test passed, and so did the other tests that ran.
- The pull request showed the same taps before and after in a recording. It is below.
- Screenshots of the menu before and after were identical, so the look did not change.
- Claude wrote down what it did not test: a real phone.

<img src="images/before-after.gif" alt="The same taps on the menu, before the fix on the left and after the fix on the right" width="560">

Left: before. Right: after.

## 6. I merged it

Now this test runs on every pull request. If the bug comes back, the check turns red.
