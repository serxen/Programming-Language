# Programming-Language

while True:
    try:
        Venue=float(input("Enter estimated cost for venue: "))
        Catering=float(input("Enter estimated cost for catering: "))
        Decorations=float(input("Enter estimated cost for decorations: "))
        Entertainment=float(input("Enter estimated cost for entertainment: "))
        Miscellaneous=float(input("Enter estimated cost for miscellaneous: "))
        break
    except ValueError:
        print("Invalid input! Please type a number (e.g., 500), not letters.")

total_cost= 0

total_cost = sum([Venue, Catering, Decorations, Entertainment, Miscellaneous])

budget = 10000.00

print("-" * 40)
print(f"Total Estimated Cost: {total_cost:.2f}")

if total_cost <= budget:
    print("Status: Within the budget.")
else:
    print(f"Status: Exceeds the budget by {total_cost - budget:.2f}.")
