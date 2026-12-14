# Evidence

## Backlog: HEARD 211 - Reordering takes as long as ordering from scratch

## Week 1: 
### Rail parity check

| Token | Figma value | `tokens.css` value | Agree? |
|---|---|---|---|
| --color-text-primary | #231F1C | --neutral-900 | Yes |
| --type-display-size | 32 | 32px | Yes |
| --space-inset-sm | 8 | 8px | Yes |
| --radius-sm | 6 | 6px | Yes |
| --target-min | 44 | 44px | Yes |
| --neutral-50 | #FAF9F7 | #FAF9F7 | Yes |
| --type-mono-size | 14px | 14px | Yes |
| --space-inset-lg | 24px | 24 px| Yes |
| --radius-full | 9999px | 9999px | Yes |
| --target-min env-high-glare | 56px | 56px | Yes |

### Density and Environment
#### Density:

| Axis | type/body | space/inset/md |
|---|---|---|
| Comfortable | 16px | 16px |
| Compact | 14px | 12px |
| Service | 24px | 24px |

#### Environment:

| Axis | Standard target/min | High-Glare target/min|
|---|---|---|
| Comfortable | 44px | 56px |
| Compact | 44px | 56px |
| Service | 44px | 56px |

#### Why is service type so much larger than comfortable? Why doesn't target/min get smaller at compact?
##### Service type is larger due to this being used in the fast-paced kitchen environment. Things need to be quick and easy to ready. Sometimes even from a distance. Target does not change with compact as the density changes the size of things on the screen, but it doesn't change the size of the fingers interacting.

### Components
#### Card: 
The card component has different variants but it packages together related sets of information, photos, meta data or it completes an action. 
#### Variants
- Basic: Holds a title and text.
- Card with Top Image: Places an image above the text.
- Card with Leading Image: Places an image leading or to the left of the text.
- Card with Metadata: Contains metadata such as pricing or prep time. 
- Card with Actions: Contains actions such as editing or removing an item.

States Handled: default, hover, focus, active, disabled, loading (skeleton)

States Not Handled: error

Rail Tokens: 
- Color: --text-primary, --text-secondary, --text-tertiary, --surface-raised, --border-strong, --text-link, --interactive-subtle, --surface-subtle, 
- Typography: --type-label-size, --type-label-line, --type-label-weight, --type-caption-size, --type-caption-line, --type-caption-weight, 
- Spacing: --space-inset-sm, --space-inset-md, --space-inline-md, --space-gap-sm, 
- Radius/Target: --radius-md, --radius-sm

 #### Input:
 The input component allows users to enter text into the field. 
 #### Variants
 - Single-line input with label and helper text: a single line text entry box with text to give direction.
 - Multi-line (text area) with character count: Ability to enter multiple lines of text and see how many characters are present in the box.

States: Default, hover, focused, filled, error, success, disabled

States Not Handled: Loading

Rail Tokens:
* Color: --surface-raised, --text-primary, --text-tertiary, --border-focus, --border-strong, --text-disabled, --surface-subtle, --border-subtle, --text-disabled, --border-error, --feedback-success, --text-error, --text-success
* Typography: --type-label-size, --type-label-line, --type-label-weight, --type-body-size, --type-body-line, --type-body-weight, --type-caption-size, --type-caption-line, 
* Spacing: --space-stack-sm, --space-inset-sm, --space-inset-md, 
* Radius/Target: --radius-sm, 

### 5-Task Script
1. You are eating at your favorite lunch spot and you want your go-to meal. Find your past order.
2. Using your order history, load your meal into your cart.
3. You decide you don't want the same side as the last time, but want to keep everything else the same. Modify this in your order.
4. When you go to your cart, you see the store is out of the drink you want. Correct this error.
5. Review everything looks good to go to checkout.
#### Revised script, kept the same for each participant
1. Find your past order. 
2. Using your order history, load your meal into your cart. 
3. Make the modifications to your reorder. 
4. When you go to your cart, review everything looks the same as the last order. 
5. Go to checkout.

---

## Sessions

### P1 — 2026-11-08, Design Review 2B: the evidence and the problem

**Consent:** Yes
**Setup:** Gave participants their role cards. \
**P1**
| Task | Completed? | Time | Stuck? | Quote |
|---|---|---|---|---|
| 1 | Y | 10:20p | No | |
| 2 | Y | 10:20p | No | "When I hit re order it doesn't show my Baja fish taco" |
| 3 | Y | 10:21p | No | "I added two of the carnitas since two of the al pastor were removed and I added two steak tacos for me since they are better than fish anyway" |
| 4 | Y | 10:24p | Irritation they had to go back to check that tacos were removed. | "irritated that my items weren't all added from the reorder because it was sold out after I hit back" |
| 5 | Y | 10:26p | No | Checkout was fine |

### Three moments worth quoting:
1. "If I was rushing and only fixed my partner's items, I wouldn't have got tacos"
2. "I didn't get stuck. Just irritated that my items weren't all added from the reorder because it was sold out after I hit back."
3. "When I hit re order it doesn't show my Baja fish tacos"
#### One thing that surprised me: The frustration was more from no notification the item out of stock was missing. 
#### How much did the role card carry? They were able to reason from it and understand what role they were taking in the situation.

**P2**
| Task | Completed? | Time | Stuck? | Quote |
|---|---|---|---|---|
| 1 | Y | 10:20p | No | |
| 2 | Y | 10:21p | No | |
| 3 | Y | 10:21p | No | "I would add an add more food button, that would be easier" |
| 4 | Y | 10:22p | No | "Didn't realize the fish tacos weren't added. I would say if something isn’t available on a specific night, a message should show up in the cart stating it isn’t available. Or maybe be grayed out on the menu with a message." |
| 5 | Y | 10:22p | No | "Checking out was easy. I didn't mind the site." |

### Three moments worth quoting:
1. "Yeah if I were rushing I would have submitted and order without my tacos because I thought they were there."
2. "I would have finished. I honestly didn’t see anything wrong with the site."
3. "I would say if something isn’t available on a specific night, a message should show up in the cart stating it isn’t available. Or maybe be grayed out on the menu with a message."
#### One thing that surprised me: The user did not notice the baja fish tacos were missing until looking back at the role card and the previous order. 
#### How much did the role card carry? They reasoned with the role card in mind, but the role card did miss the specifics on what they were wanting to order for themselves. 

### Framed Problem:
Repeat guests who are reordering their same meal are met with a modified cart without any warning or notification. Both participants expressed frustration with not realizing their item was not in the cart and would have missed this in a hurry. One did not notice it wasn't added until after the fact, another noticed it was due to being out of stock, only when they went to add another item. The silent change violates usability heuristic #1: Visibility of System Status. This is due to failing to notify the users that their items were out of stock and not added to the cart. This ties into the 58% reorder completion rate. 

### Success Measure:
Users are no longer stuck checking their order to their past order to make sure everything was added, they would be immediately aware of unavailable items or price changes. This eliminates the user from having to cross-check their past order by going back and abandoning their cart due to time constraints. 

## Pre-Registered Measures - 2026-11-09
1: **One measure:** One measure that I chose is whether the participants noticed the out-of-stock item missing from their cart. \
2: **Current number:** 1 of 2 participants noticed the out-of-stock Baja Tacos missing from their cart, and this was due to stumbling upon it when they went back to add another item. It was not a conscious choice. \
3. **Success and Failure Thresholds:** Success would be measured by no participant having to leave the cart to know an item was not added due to being removed or out of stock. Failure would be determined if any participant missed the items being removed from the cart. \
4. **Confounds:** The user in week 6 testing may notice the out-of-stock item immediately due to the earlier test and recognize this. The design in week 6 may also be too "easy" compared to a real environment with daily changes or stock updates. \
5. **Measure in production:** An acknowledgment of out-of-stock/changed item alerts that is tracked would give data about how many users read or noticed the change. 

## Week 6 Comparison Report — Design Review 6A (HEARD-211)

### 1. Method
* **Script used:** identical to Week 2.
* **Participants:** Same 2 people as week 2.
* **Consent line read:** yes

| Participant | Device | Role card | Recruited how |
| :--- | :--- | :--- | :--- |
| **P1** | Mobile Browswer | Same Week 2 role card | Returned from Week 2 session |
| **P2** | Mobile Browser | Same Week 2 role card | Returned from Week 2 session |

### 2. Raw results 

| Task | P1 (wk2) | P2 (wk2) | Wk6 first (P1) | Wk6 second (P2) | 
| :--- | :--- | :--- | :--- | :--- | 
| **1. Find your past order** | Y / 10:20p | Y / 10:20p | Y / 1s | Y / 1s | 
| **2. Load meal into your cart** | Y / 10:20p | Y / 10:21p | Y / 2s | Y / 8s | 
| **3. Make modifications to your reorder** | Y / 10:21p| Y / 10:21p | Y / 38s | Y / 44s |
| **4. Review cart looks the same as last order** | Y / 10:24p Stuck: had to hit Back to discover missing Baja Fish Tacos | Y / 10:22p Missed missing Baja Fish Tacos until checking role card | Y /  12s | Y / 10s | 
| **5. Go to checkout** | Y / 10:26p | Y / 10:22p | Y / 7s  | Y / 10s | 

### 3. The pre-registered measure 

* **Week 2 One measure:** One measure that I chose is whether the participants noticed the out-of-stock item missing from their cart. 
* **Week 2 Success and Failure Thresholds:** Success would be measured by no participant having to leave the cart to know an item was not added due to being removed or out of stock. Failure would be determined if any participant missed the items being removed from the cart.
* **What happened:** In Week 2, 1 of 2 participants noticed the missing Baja Fish Tacos (and only after navigating back to the menu), while 1 of 2 missed the removal completely. In Week 6, 2 of 2 participants immediately spotted the sold-out Baja Fish Taco warning inside the cart and swapped it before advancing to checkout. 
* **Did I hit it?** Yes, 2 of 2 participants noticed and resolved the out-of-stock item inside the cart without navigating back to the menu. 

#### 4. Why this comparison is unfair to the original?
**1. The People.** I retested using the same 2 people as week 2's test. The missing Baja Fish Tacos were already in their memory versus discovering it for the first time. 
**2. Synthetic data.** The build features a fixed out of stock item and doesn't actually work off of a live inventory of items. Meaning this doesn't take into account an item going out of stock while in the cart before processing a payment. 
**3. Scope.** My build only covers the 3 screens currently, order, cart and choose pickup. The live system would cover the entire checkout process and live order submission to Heard Line.
**4. Missing business reality.** Multiple out of stock items, live inventory changes while items are in the cart, a smart system to determine the next best suggestion for the out-of-stock item review, and ingredient modifications that might be out of stock (example, the item is in stock but out of sour cream). 
**5. Tester expectations.** Both participants were aware this is student work and made them forgiving and patient when navigating.
**6. Moderator effect.** My 5 steps follow the path I knew I wanted my users to take and this could have gave clues to where I wanted them to go. 
**7. Role Card Focus.** The users being focused on the role card and needing clarification from me could have skewed some of the results. For instance, P2 did not understand that Baja Fish Tacos where their go-to item and didn't know if they were allowed to swap the item in their role and asked for the clarification to proceed. 
**8. Time-logging method difference.** In Week 2, I recorded clock timestamps, rather than seconds per task in week 6. Since the two sessions did not capture time the same way, any side-by-side comparison of speed is approximate rather than exact. This is why my results will have to be based on task completion over time to complete the task. 
**The honest question:** how much of your result do you think is the design, and how much is everything above? I think about 50% of the result is from the design itself. The blocked pick up time and red alerts advising of the item review make it impossible to miss since it is needed to move forward in the cart. However, in testing my users were aware of the missing fish taco this time from their previous test in week 2 and knew they had to modify this already. 

### 5. The framing sentence
* Directional signal from four sessions, not statistically meaningful.
* Before this could ship, we'd need to run a live test with 200 returning guest participants measuring reorder completion rate and accuracy of items, and the result that would settle it is a decrease in the reporting of abandoned reorder carts and missing item complaints from users that did not end up adding the item to their cart.

### 6. What I'd change now:
* These sessions showed me there are still some updates that could make the reordering process easier. This includes giving the swap option to all items in the cart to make it easier to update existing items, as 1 of 2 users stated, this can easily be replicated from the swap feature built into the "review item" section. Another update is the alert before clicking reorder that an item is out of stock, noted by 1 of 2 users. This is a good update but it can be deferred due to the "order again" updates being on hold this quarter. 
