# **Activity Selection**


```python

def activity_selection(activities):
    activities.sort(key=lambda x: x[2])
    selected = []
    selected.append(activities[0])
    last_finish = activities[0][2]

    for i in range(1, len(activities)):

        start = activities[i][1]
        finish = activities[i][2]
        if start >= last_finish:

            selected.append(activities[i])

            last_finish = finish

    return selected

print("      ACTIVITY SELECTION")

n = int(input("Enter number of activities: "))
activities = []
for i in range(n):

    print(f"\nActivity {i + 1}")
    name = f"A{i + 1}"
    start = int(input("Enter start time: "))
    finish = int(input("Enter finish time: "))

    if finish <= start:
        print("Invalid time! Finish must be greater than start.")
        exit()

    activities.append((name, start, finish))

selected = activity_selection(activities)

print("       SELECTED ACTIVITIES")


for activity in selected:

    print(
        f"{activity[0]} | "
        f"Start: {activity[1]} | "
        f"Finish: {activity[2]}"
    )


print("Total Selected Activities:", len(selected))

```