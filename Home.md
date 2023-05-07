Here's a simple implementation of the Quicksort algorithm in Go:

```go
package main

import (
	"fmt"
	"math/rand"
	"time"
)

func quicksort(arr []int) [] int {
	if len(arr) < 2 {
		return arr
	}

	left, right := 0, len(arr)-1

	pivotIndex := rand.Int() % len(arr)

	arr[pivotIndex], arr[right] = arr[right], arr[pivotIndex]

	for i := range arr {
		if arr[i] < arr[right] {
			arr[i], arr[left] = arr[left], arr[i]
			left++
		}
	}

	arr[left], arr[right] = arr[right], arr[left]

	quicksort(arr[:left])
	quicksort(arr[left+1:])

	return arr
}

func main() {
	rand.Seed(time.Now().UnixNano())
	arr := []int{3, 6, 8, 10, 1, 2, 1}
	fmt.Println("Before sorting:", arr)
	fmt.Println("After sorting:", quicksort(arr))
}
```

This implementation uses the Lomuto partition scheme. The pivot is chosen randomly for an average case scenario to avoid poor performance on already sorted arrays. The function `quicksort` modifies the input array in-place and also returns it as output.

```mermaid
graph TB
    A[Input: Unsorted array] --> B{Select pivot}
    B --> C[Divide array into two parts]
    C --> D[Elements less than pivot]
    C --> E[Elements greater than or equal to pivot]
    D --> F{Is D size > 1?}
    E --> G{Is E size > 1?}
    F -->|No| H[Sorted subarray D]
    G -->|No| I[Sorted subarray E]
    F -->|Yes| B1{Select pivot in D}
    G -->|Yes| B2{Select pivot in E}
    B1 --> C1[Divide D into two parts]
    B2 --> C2[Divide E into two parts]
    C1 --> D1[Elements in D less than pivot]
    C1 --> E1[Elements in D greater than or equal to pivot]
    C2 --> D2[Elements in E less than pivot]
    C2 --> E2[Elements in E greater than or equal to pivot]
    D1 -.-> F
    E1 -.-> F
    D2 -.-> G
    E2 -.-> G
    H --> J[Merge sorted subarrays]
    I --> J
    J[Output: Sorted array]
```
