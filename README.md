# create an array
arr = [10, 20, 30, 40, 50]

# element to search
key = 30

# linear search
found = False

for i in range(len(arr)):
    if arr[i] == key:
        print("Element found at position", i + 1)
        found = True
        break

if not found:
    print("Element not found")# Data-structure-practical-program-14
