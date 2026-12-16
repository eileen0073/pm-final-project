# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** One-Tap Mark Delivered: a single large button on the driver's current stop screen that marks the stop delivered in one tap, replacing today's 3 taps across 3 screens.
- **My finalized Must-Haves (after overriding the AI):** 1. One-tap action: a single tap marks the stop delivered, with no extra screens. The button itself changes to "Delivered."
2. Current stop shown first: the driver doesn't have to search for the right stop before tapping.
3. Large, thumb-reachable button: works one-handed, in the rain, while holding a package.
4. Dispatcher sees the update: the stop's status changes on the dispatch board, so no text is needed.
- **What I demoted from Must → Should/Won’t, and why:** I moved the separate "Delivered" confirmation from Must to Should. Drivers can still mark a stop delivered in one tap without it, and the button changing to "Delivered" is enough feedback for the pilot. With 2 engineers and 4 weeks, I'd rather spend the time making the tap and the dispatcher update reliable. I kept the other four because removing any one would bring back extra taps, two-handed use, or texting the dispatcher.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** What happens when the update fails: the stop stays "Pending" and the driver is told to try again. A vague brief would only say "make it one tap" and miss that a false "Delivered" would send drivers back to texting their dispatcher.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** The prototype showed that a driver could get stuck. My PRD said that if the customer isn't home, the stop stays "Pending", but "Next stop" only appeared after a delivery. So the driver had no way to move on without falsely marking the stop delivered. The same thing happened when there was no signal.

I updated the PRD so drivers can tap "Skip for now" on a pending stop. The stop stays "Pending", the next one opens, and skipped stops come back at the end of the route.

I also added a short "Sending…" state between the tap and "Delivered", because the PRD only defined "Pending" and "Delivered".
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://github.com/eileen0073/pm-final-project/blob/main/04-roadmap/one-tap-mark-delivered.png
