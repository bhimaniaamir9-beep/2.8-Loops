# 2.8-Loops
1. Sum 10 Recent Flipkart Order Prices with a for Loop
Iterate through the list of order prices and accumulate each price into a running total:

Python
flipkart_orders = [499, 1299, 799, 2499, 349, 899, 1599, 599, 1149, 649]
total_spent = 0

for price in flipkart_orders:
    total_spent += price

print(f"Total amount spent across {len(flipkart_orders)} orders: ₹{total_spent}")
2. Zomato Delivery Countdown Timer with a while Loop
Start minutes at 10 and print the remaining time on each iteration while minutes >= 0, decrementing by 1 each step:

Python
minutes = 10

while minutes >= 0:
    print(f"Delivery arriving in {minutes} minute(s)")
    minutes -= 1
3. Stop at the First Post Over 1,000 Likes Using break
Track how many posts you inspect with a counter, stop immediately with break when a post has greater than 1000 likes, and print the count:

Python
post_likes = [240, 580, 910, 1420, 670, 2100]
posts_checked = 0

for likes in post_likes:
    posts_checked += 1
    if likes > 1000:
        break

print(f"Posts checked before finding >1000 likes: {posts_checked}")
4. Print 8 Spotify Playlists with enumerate(..., start=1)
Pass start=1 to enumerate() so numbering begins at 1 instead of 0:

Python
playlists = [
    "Chill Vibes",
    "Workout Hits",
    "Late Night Indie",
    "Focus Beats",
    "Road Trip Anthems",
    "Acoustic Mornings",
    "Throwback Pop",
    "Study Lo-Fi",
]

for position, name in enumerate(playlists, start=1):
    print(f"{position}. {name}")

  1. Loop Control Statements: break, continue, and else
break: Immediately exits the innermost enclosing for or while loop, skipping any remaining iterations and jumping straight to the code after the loop.

continue: Skips the rest of the current loop body for that single iteration and jumps directly to the next iteration (re-evaluating the while condition or pulling the next item from the for iterable).

else on a loop: Runs only when the loop finishes normally (exhausts the iterable or its while condition becomes False)—it is skipped if the loop exits early via break. Think of else as "no break occurred".

Python
scores = [45, 72, 88, 61]
target = 95

for score in scores:
    if score == target:
        print(f"Found exact match: {score}")
        break
else:
    # Runs because 'break' never triggered
    print(f"No score matched {target}.")
2. Using continue Cleanly in Filtering Loops
continue is handy when you want to skip invalid or irrelevant items without wrapping the rest of the loop body in a deep if block:

Python
orders = [499, -20, 1200, 0, 850]
valid_total = 0

for amount in orders:
    if amount <= 0:
        continue  # Skip invalid or zero-value entries
    valid_total += amount

print("Valid order total:", valid_total)
3. Common Pitfalls with while Loops
Infinite loops from forgetting to update the loop variable: If the condition relies on a variable like minutes or index and you forget to change it inside the loop, the condition stays True forever.

Using continue before the update step: If minutes -= 1 sits after a continue, hitting continue jumps back to the top without decrementing minutes, trapping the loop in an infinite cycle. Always update the counter before continue (or prefer a for loop when iterating over a known sequence or range).

Mutating a list while looping over it with an index: Removing items with .pop(i) shifts later elements left, causing you to skip items or hit an IndexError. Build a new filtered list or iterate carefully.

Off-by-one stop conditions: Mixing up < and <= (or starting at 0 vs 1) can run one fewer or one extra iteration than intended.

Python
# Safe countdown example: update happens on every iteration
minutes = 3
while minutes > 0:
    print(f"Remaining: {minutes}m")
    minutes -= 1
print("Done")

1. Index Stepping -> for with range()
When a while loop increments a counter just to step through indices—or step by a custom interval like every 2nd item—range(start, stop, step) handles the bounds and increment in one place:

Python
# Tricky while loop: manual index and step risk off-by-one or infinite loops
prices = [199, 299, 399, 499, 599]
i = 0
even_slot_sum = 0
while i < len(prices):
    even_slot_sum += prices[i]
    i += 2

# Cleaner for loop with range(start, stop, step)
even_slot_sum = sum(prices[i] for i in range(0, len(prices), 2))
2. Index + Value Tracking -> for with enumerate()
When you need both the position (1-based rank, row number, or index) and the element itself, enumerate(..., start=1) removes manual counter bookkeeping:

Python
# Tricky while loop: easy to forget rank += 1 or idx += 1 before a branch
tracks = ["Midnight City", "Sunflower", "Blinding Lights"]
idx = 0
while idx < len(tracks):
    print(f"#{idx + 1}: {tracks[idx]}")
    idx += 1

# Cleaner for loop with enumerate()
for rank, track in enumerate(tracks, start=1):
    print(f"#{rank}: {track}")
3. Walking Parallel Sequences -> for with zip()
When a while loop advances a shared index across two or more lists, zip() pairs matching elements directly and stops cleanly when the shortest sequence ends:

Python
# Tricky while loop: must guard against mismatched lengths manually
items = ["Pizza", "Burger", "Pasta"]
quantities = [2, 1, 3]
idx = 0
while idx < len(items) and idx < len(quantities):
    print(f"{quantities[idx]}x {items[idx]}")
    idx += 1

# Cleaner for loop with zip()
for qty, item in zip(quantities, items):
    print(f"{qty}x {item}")
When while Is Still the Better Choice
Keep a while loop when the number of iterations is unknown upfront and depends on a condition changing dynamically—such as retrying a network request until success, reading a stream until empty, or waiting for user input to satisfy a rule.
