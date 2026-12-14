# Decisions

## Backlog: HEARD 211 - Reordering takes as long as ordering from scratch

## 2026-10-30 — Backlog
- What I decided: I chose backlog HEARD 211
- Why: I chose this because I related to the reason but also it felt simple enough to really be able to focus on sharpening my skills with Figma and Github. Especially being newer to using Github.
- What I gave up: Choosing a more complex but rewarding topic
- What would change this: Nothing currently. 

## 5-Task Script Reasoning
1. You are eating at your favorite lunch spot and you want your go-to meal. Find your past order. 
2. Using your order history, load your meal into your cart.
3. You decide you don't want the same side as the last time, but want to keep everything else the same. Modify this in your order.
4. When you go to your cart, you see the store is out of the drink you want. Correct this error.
5. Review everything looks good to go to checkout.
### My reasoning behind these tasks are to get a clear picture of the users natural journey from opening the app to checkout of ordering a common meal.

## 2026-11-04 — Gaps - AI Conversation Log
- Tool: Bolt
- What for: Conversation with Dev Raman regarding gaps.
- Conversation:
- Me: Do you have the average order completion time for fresh orders vs reorders? Do you have the drop-off rates for fresh orders vs reorders as well?
- Dev: No on both, mostly.
Completion time: I don't have it. Never measured. No instrumentation for time-to-complete.
Drop-off by fresh vs reorder: I have a related pair but not what you're asking for. Overall checkout completion is 71%. Reorder completion is 58% — reorder gets tapped more, finished less. But I don't have a clean "fresh order completion" number separate from the 71% overall. The 71% includes reorders. So I can't hand you a fresh-vs-reorder drop-off comparison; I can only tell you reorder underperforms the average.
And neither breaks down by step. That's the thing I most want and don't have. If your design makes step-level drop-off measurable, put that in the handoff — it's worth something to me on its own.
Where to go if you need it: I'd ask Nate whether we log timestamps per checkout step. If we do, the number exists and nobody's pulled it. If we don't, it's a week of work and it's not on the Q4 list.

## 2026-11-08 - Gap Closures
### Three Gaps
### Gap #1 - The missing number
##### The Gap: 
The ticket claims that “reordering takes as long as ordering fresh.” However, the ticket does not provide any metrics for how long order entry takes for a fresh order versus a reorder. It also does not provide the drop-off rate difference between a fresh order and a reorder, but states reorders are “completed less often than a fresh order”. 
##### What I found: 
•	Overall order completion rate is 71%, and this includes both fresh and reorder data. \
•	Reorder completion rate is 58% \
•	No data on how long average order entry takes
##### Source: PM pack data, confirmed by Dev. 
##### What it changes:  I cannot go off data for when a user drops off in their reorder, so I will need to rely more on user testing to see when users drop off on their reorder. 
### Gap #2 – Solution disguised as a problem
##### What the ticket asks for: 
The ticket explains that the error is the reorder button just dumping the whole order into the cart and making reordering smarter.  
##### The problem underneath it: 
The problem is once the reorder is in the cart and errors with missing order components or being unable to do different customizations.
##### How I know they're different: 
A reorder is a simple click and should dump into the cart, whereas a smarter reorder allows for customization before finalizing and checking out.
##### Does the proposed solution address the real problem? 
Partly; consistent orders for reorder are what a customer wants. If available, it should be as simple as dumping it into the cart. However, the reordering does stand to be “smarter” as to be able to see or adjust if pricing, items, or ingredients have changed or are out of stock since the last order. 
### Gap #3 – Unstated Constraint
##### The constraint: 
The lack of user accounts and login requirements. We don’t ask for notification permission on someone’s first take-out order. 
##### Where I found it: HEARD-219 regarding constraints of group orders. 
##### Why the ticket doesn't mention it: Dev’s goal is to manage around all of the issues and maintain an accountless requirement. He wants the focus specifically on the order entry. 
##### What it rules out: The ability to save an item as a favorite on the account or anything related to notifications of out-of-stock or changed items. 

## Design Review 3: Tradeoff Analysis 11-13-2026

| | Option #1: Alert Banner in Cart (Cheapest Option) | Option #2: Pre-Card Alert Pop-Up | Option #3: In-Cart Alert and Blocked Checkout |
| :--- | :--- | :--- | :--- |
| **What it is** | A top-of-cart alert advising in the cart that an item was removed from the reorder. The flow is still the same as it is presently. | A dialog box pop-up after clicking order again, that causes the user to acknowledge the unavailable item and choose a replacement from the menu themselves if they want before getting to the cart. | All items dumped in the cart as previously, but it separates the items that need reviewed or swapped before it allows you to checkout. |
| **Costs the user** | Easy to overlook if in a rush. Visual clutter. | More clicks and friction. A slower process of checking out. | Requires resolution of the issue before going to checkout. Limited swap options based on similar results. |
| **Costs the system** | **Small:** While `RAIL.md` does not have a specific banner component, this could be built using the existing `rail-card`. No changes to the cart structure. | **Small-Medium:** The dialog box component and the button components are already available. Just needs to filter the out of stock items for the prompt. | **Medium-Large:** The dialog box, buttons, and list-row options are already available to be used. However, this would require a new build logic system of swaps to choose from and validation to unlock the checkout feature. |
| **What it assumes** | It assumes the user will look at the banner before going to the next part of the checkout. | It assumes the user wants to be alerted before getting to the cart of the removed items. | It assumes the user wants to make all of their changes in the cart directly and that the blocked checkout forces the user to address the items that need removed or edited. |
| **What would kill it** | Testers ignoring the card and going through the cart as they did before, especially if they are rushed. | Users clicking out of the pop up without acknowledging what it was, just to get to the cart | Users abandoning their cart due to not being able to figure out how to advance to the checkout |

## Week 4 Direction 11-21-26
#### Choice: Option 3
I chose to move forward with option 3 after reviewing Marisol's memo this week. Marisol stated that this quarter we would be unable to make changes to the order history list due to being tied up with another project. Initially based on preference test, I was leaning towards options 2 as two of three users preferred it, one user preferred 3. My pivot to option 3 is based on the user test from week 2. P1 and P2 during the user test in week 2 expressed concerns with continuing through the cart without noticing the missing item, especially if rushing to get the order completed. Option 3 would keep these users in the cart and prevent them from continuing until completing the task.
#### What the data doesn't tell me:
The data does not answer if a rushing user would be able to successfully manage through the cart without abandoning their order. There is also no current data on why reorders are abandoned currently. 
#### What would have changed the decision:
What would have changed my decision away from option 3 would have been if users testing the design ran into issues understanding what item they needed to review or clicked on the greyed out checkout option. This would have shown there wasn't clear direction. 
#### What happens to the other two options?
Option 1: Alert Banner in Cart. This option is deferred. The in cart alert pop could be folding into option 3 at a later date. This is the cheapest build as we have all of the component currently. \
Option 2: Pre-Cart Alert. This option is deferred. Although the Order History is tied up this quarter, this may open up next quarter. 
#### Heard setting the direction touches:
This would affect any re-ordering settings. Restaurants could choose to have the blocked cart review toggled on or off. On the off state, this would act as it doesn't currently. 

## Marisol's Memo Reply:
Re: quick note before Friday
Good morning, Marisol, 
Quick clarifying question to start: When you say we cannot change the order history list this quarter, does this mean the order history list and any pre-cart banner interceptions tied to it are off the table? \
If I don’t hear back by Thursday, I will assume the pre-cart intercepts are locked due to the order history list and work on building inside the cart itself. Sticking to the cart flow will still help users catch missing items before checking out, and if that is off track, we can easily pivot the changes to pre-cart alerts.  \
I am counter-proposing option 3, the in-cart alert with blocked checkout. This defers options 1 and 2, which we can revisit later, especially if user testing shows the issue occurs before the cart. However, with this quarter’s constraints on editing the order history list, this plan keeps the ability for users to change out their items and continue to checkout. It uses components, such as cards we already have built, to keep down the cost. \
The trade-off: Blocking checkout until an unavailable or unreviewed item is resolved would reduce incomplete orders. However, it comes at the cost of adding an extra step and risking drop-offs for users in a rush. \
Reversibility: This could be completely reversed since the change doesn’t require any structural changes or altering the order history lists. Restaurants could even choose to toggle the checkout-blocking setting off if they choose. That matters because if reporting shows too much friction or points to a different spot in the flow, we can adjust or pull it back next quarter without the changes being locked in. 

### Week 4 Follow-ups:
In week 2's session, P1 did not see the item missing until it was loaded into the cart and P2 did not notice the missing item until they would have moved to checkout, but still in the cart. However, the current state after tapping reorder, dumps the reorder as is and omits missing items without warning. There isn't a current space after tap and before cart. \
With P1 noticing in the cart, but not liking they had to leave to cart to find a new item and P2 not noticing the missing item and moving toward checkout, I believe the in-cart alert/cart block won't add many extra steps but gives the user the ability to correct the order in cart. \
Currently there is no checkout-blocking togged in Heard today, this is a setting I am proposing to allow the restaurants more freedom to make this choice, especially if they are one that doesn't have edited or out of stock items typically.

### Week 4 Design Choices:
- In my week 4 design, in multiple instances I needed to detach the list-row instances in order to modify them for menu items. More of a workaround used was to remove the icon in the list-row with price, then rearrange the text so the title and price aligned with the description underneath. If the workaround was extended into it's own list-row state, it would cut down on needing to edit multiple items and help with consistency. The items already exist to do this.
- Another list-row work around I only had to use one or two times was adding an independent button to a list row item. This doesn't need to be added as a state as it was used less than 3 times overall. 
- Detached items: In the designs I detached instanced of the list-row in order to edit to add buttons or text that wasn't an option prior.
Primary Device Target: Phone at comfortable. This is due to many people ordering on the go from their phones. \
What differs: In the phone layout it features a 1 column scroll with sticky header and footer. In the desktop version, it has 2 different columns with the right column locked showing the total and next steps. This keeps the CTA visible while scrolling on the left side. 

### States List:
Screen 1: Menu & Reorder Screen.
- Applied: Default, Focus, Active, Loading, Disabled. Desktop Only: Hover
- Excluded:
- Error: Errors are addressed in the cart/screen 2 versus the main page.
- Empty: There is no input to prompt an empty state. If an item is out of stock it would be disabled.

Screen 2: Cart
- Applied: Default, Focus, Active, Disabled, Error, Empty, Loading. Desktop only: Hover
- Excluded: None, all of the states are relevant on this screen

Screen 3: Pickup Time
- Applied: Default, Focus, Active, Disabled, Error, Loading. Desktop Only: Hover
- Excluded: Empty, No ability to reach this screen with zero items.

String Changes/Additions:
- Review Banner for 1 item: "1 item is sold out- swap or remove to proceed"
- Review Banner for multiple items: " [count] items are sold out - Swap or remove to proceed"
- Confirmation for 1 item swap: "1 item was swapped - proceed to checkout"
- Confirmation for multiple items swapped: "[count] items were swapped - proceed to checkout"
- Confirmation for 1 item removed: "1 item was removed - proceed to checkout"
- Confirmation for multiple items removed: "[count] items were removed - proceed to checkout"
- Confirmation for all items available: "[count] items total - Everything Available to checkout"
- Empty Cart after reorder: "Your cart is empty. All items from your previous order were removed or sold out."

### Entry 11/29/26

**Week:** 5
**Task:** Build — Heard Guest
**Tool:** Claude

**Prompt (what you asked):**
Generate a single HTML file using the tokens.
I'm building a working version of Heard Guest.

SYSTEM RULES — follow these exactly:
- Use ONLY components from rail/components/
- Use ONLY token values from rail/tokens.css

- Do not invent colors, spacing, type sizes, or components
- Density mode: comfortable for phone, compact for desktop

- Environment mode: standard
- Minimum touch target: 44px

FLOW:
[Screen 1: Order Screen] → [Screen 2: Cart Review] → [Screen 3: Pickup Time] As seen in the Figma Screenshots

Components used:
Screen 1:
- Rail Badge - Info status. States: Default
- Rail Button - Secondary. States: Default, Active, Focus, Loading
- Rail Tabs - Underline. States: Default, Active, Focus
- Rail List Row. States: Default, Active, Focus, Disabled
- Rail Button - Primary. States: Default, Active, Disabled, Focus, Loading
Screen 2 with review:
- Rail Button "Back". Style Ghost. States: Default, Active, Focus, Loading (desktop: hover)
- Rail Badge "1 of 5". Style Default. States: Default
- Rail Badge "review item". Style "error or success". States: Default
- Rail List Row detached for item to review. Adding attached components "swap" rail button (Style: primary. States: default, loading, active, focus(desktop: hover)) and "remove" rail button (Style: Secondary. States: default, loading, active, focus(desktop: hover))
-Attached Rail List Row with price, included in a frame with a rail.stepper/default (default, focus, active, disabled(desktop: hover)) and rail.button/ghost (default, focus, active(desktop: hover)) . At the bottom of the frame is a Rail.Input/default (default, focus, filled, error(desktop: hover))
Rail.input/default (default, focus, filled, error(desktop: hover)) for promo code in a frame with a rail.button/secondary (default, focus, active, disabled, loading(desktop: hover))
Bottom row: Rail.Badge/error or success. State: default. 
Pickup Button: Rail.button/primary/disabled. State: Default, disabled, active, focus, loading (desktop: hover). 
Screen 3:
- Rail Button "Back". Style Ghost. States: Default, Active, Focus, Loading (desktop: hover)
- Rail Badge "2 of 5". Style Default. States: Default
- Rail Badge - Info status. States: Default
- Rail.select/disabled (states: disabled, default, active(desktop: hover))
- Rail.input/default. (states" Disabled, default, active, error, empty(desktop: hover))
-Pickup Button: Rail.button/primary/default. State: Default, disabled, active, focus, loading. (desktop: hover)
Strategy:
User: Heard Guest web ordering, phone primary use, desktop secondary. This is for the customer ordering, or more specifically reordering their previous order. The flow is the user taps order again on the menu screen (screen 1). This loads the order into the cart (screen 2). The user goes to view order and if an item is out of stock, they have to review if they want to swap the item with another one in the menu, or remove the item. They cannot proceed due to a blocked "choose pickup time" button until the item is swapped or removed. Once the review is resolved, the user can proceed to the pickup time portion of the cart as currently (screen 3)

CONTENT:
-Restaurant: Taquería La Brasa
-1841 Alum Rock Ave · Pickup only
- Ready in about 20 minutes
- Order Again: Thursday. 2x Al Pastor Taco, Baja Fish Taco, Chips & Guacamole, Horchata
Tacos: (Served on two corn tortillas unless you say otherwise.)
- Al Pastor Tacos: Spit-roasted marinated pork, grilled pineapple, white onion, cilantro. $4.25 each
- Carna Asada Taco: Grilled skirt steak, white onion, cilantro, lime. $4.75 each
- Carnitas Taco: Pork shoulder confited slow, then crisped on the plancha. $4.50 each
- Baja Fish Taco: Beer-Battered rockfish, cabbage slaw, chipotle crema, pickled red onion. $5.25 each. Status: Sold Out
- Nopales y Hongos Taco: Grilled cactus paddle, oyster mushrooms, queso fresco, toasted pepitas. $4
Burritos: Bowls come in a compostable container. Burritos come wrapped in foil.
- Slow-Braised Beef Barbacoa Burrito with Black Beans, Mexican Rice and Salsa Roja: Chuck braised overnight with guajillo and bay, wrapped in a flour tortilla. $13.50
- Chicken Tinga Burrito: Shredded chicken in chipotle and tomato, lettuce, queso fresco. $12
- Sweet Potato & Poblano Bowl: Roasted sweet potato, charred poblano, pepitas, salsa verde. $11.75
Sides:
- Chips & Guacamole: Made to order. Chips fried this morning. $7.50
- Elote: Grilled corn, crema, cotija, chile powder, lime. $5.00
- Frijoles Charros: Pinto beans simmered with bacon, chorizo, and jalapeño. $4.50
- Arroz Rojo: Tomato rice with peas and carrot. $3.50
Drinks:
- Horchata: Rice and cinnamon, made in house every morning. $4
- Agua de Jamaica: Hibiscus, lightly sweetened. $4
- Mexican Coca-Cola: Glass bottle, cane sugar. $3.75
- Topo Chico: Mineral water, glass bottle. $3.25

**Output (what the AI produced):**
AI produced a working version of Heard Guest, up until page 2 of the cart.

**Decision:** modified

**Rail violation:**
- Rail used compact density for the desktop screen, but it did not make the adjustments to having 2 columns for the desktop version, as shown in Figma. This was due to me not clarifying the difference in desktop versus phone sizing at first. 

**What you changed:**
- I clarified the difference in the screen sizes, what was considered phone sized browser and desktop sized browser. This corrected the compact versus comfortable states. 

**Rail Audit 1:**
- What's different? The list-row buttons on the main screen now have buttons included to "add the item".
- Whose fault? It was not specified that clicking the item specifically would prompt a new pop up box with further questions regarding the item. 
- What did you do? Deferred it. This could be a good update for a different project later on as it helps clarify to the user they are adding an item. For the time being i corrected AI to make this appear more like the Figma design and include a pop-up with more details and to add individual items there. This reduced visual clutter.
- 
**Rail Audit 2:**
- What's different? The checkout screen was missing a stroke at the bottom of the item review section in the color border/focus. 
- Whose fault? This was my fault due to not specifying to keep this accent and the color it was specifically. The AI also automatically filled in border-error over border-focus. 
- What did you do? Asked the AI to correct the line missing and add the correct color A5300E instead of the close (but incorrect) ef4444. 

**Rail Audit 3:**
- What's different? I ran the HTML file into the rail conformance checker and it found 40 hard coded values. 
- Whose fault? This was my fault. I realized I did not provide Claude with the Rail.MD file for context. 
- What did you do? I provided Claude with the rail.md file and advised it to only use the information from rail.md, the component files, and tokens.css to make sure everything was good. The checker still returned 40 hardcoded values. I reviewed the page in dev mode in chrome to check variables now conformed with rail.md.

***Rail Audit 4:**
- What's different? The rail badge on the cart screen is centered in the Claude version and centered left in my Figma version
- Whose fault? My fault as the centered left was an clarified in the banner. 
- What did you do? Asked claude to correct alignment format. Claude updated the file accordingly to centered-left.

***Rail Audit 5:**
- What's different? The background in my figma design uses surface-brand-subtle but Claude used surface-subtle instead.
- Whose fault? Claude/Myself. Claude auto-filled but did not pay attention to the color. 
- What did you do? Asked claude to correct the background to surface-brand-subtle.

### One-Shot vs. Piecework:
One shot worked best at first to set up the initial build of the single file prototype. This helped to get the basis of everything set up as a launch point. Then switching to piecework to made edits, such as the left-aligned badges or background color correction. This kept it so once the behaviors were correct, the piecework did not change those overall behaviors. 


## Week 6 Session Feedback Change #1
1. **The finding:** The ability to swap items that need review (either out of stock or removed), directly in the cart does not apply to the existing items in the cart. Causing users to have to leave the cart and go back to the menu to swap available items. This was a pain point during the week 6 user testing by 1 of 2 participants.
2. **What I changed:** Adding a button for "Swap" to every item in the cart grants the ability to swap out items directly in the cart. This button next to the remove button on each item keeps up the visual consistency of the out-of-stock review items. This keeps components already created.
3. **Addressing finding:** This change addresses the finding directly by adding the ability to swap items directly in the cart. Making it even easier to continue with the re-order quickly.
- **Before:** No ability to swap out items in the cart for a similar item.
- **After:** The ability to swap an item directly in the cart.

In my week 6 session, my participants provided me with 3 items of feedback, only one of them was actionable.

### Deliberately not fixed:
1. **A Pre-cart Out of Stock Warning:** This is an alert before adding the order to the cart. 1 of 2 participants expressed the need to see an alert ahead of time. However, this quarter any changes to the reorder section of the main screen are tied up in another project per Marisol's constraint. This can be deferred for a future project.
2. **Role Card Change:** 1 of 2 participants got stuck on the scripting of the role card and expressed that they didn't know what item to swap their Baja tacos out for, or if it was allowed. This is a change that does not affect the user interface and more related to the test itself.

### Stranger Test Gaps:
1. **Background color:** "Style the background color in --primary-50, cards in #FFFFFF, text default in --neutral-900, accents in --primary-700, warning in --red-500."
2. **Density:** "Use a single-column layout on phone screens and a two-column layout on desktop screens, with at least 44px tap targets."
3. **Special Instructions Input Component:** "Include an input field for special instructions on each item list row"
4. **Total with tax:** "The total is including taxes and fees in the summary at the bottom of the screen. "
5. **Alignment:** "Left-align labels and badges (such as the review badge) with their surrounding elements instead of centering them. Each item total would be aligned to the right of the list row"

**Test Re-Run Results:** I added all 5 stranger gap corrections. The results did provide closer results than the original run. One notable correction still needed is the color, Claude filled in a gap with the color as the error badge had black text on a dark red button and this caused it to fail the contrast checker due to not being clear it should have been a lighter color.
