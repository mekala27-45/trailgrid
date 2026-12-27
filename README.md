# trailgrid

Hiking trail maintenance planner in Go with segment condition, crew scheduling, and live demo.

## Features

- **Segment condition:** record tread, drainage, signage, erosion, and hazard status for each trail segment.
- **Crew scheduling:** match volunteer crews to priority segments by date, skills, tools, and group size.
- **Prioritization:** rank work by condition severity, visitor use, and safety impact.
- **Live demo:** run the self-contained Go example below to see a sample maintenance queue.

## Live demo

```go
package main

import "fmt"

type Segment struct {
    Name string
    Condition int // 1 = good, 5 = urgent
    Crew string
}

func main() {
    segments := []Segment{
        {"Ridge Loop A", 4, "Saturday crew"},
        {"Creek Crossing", 5, "Trail stewards"},
        {"Meadow Spur", 2, "Unassigned"},
    }
    for _, s := range segments {
        if s.Condition >= 4 {
            fmt.Printf("Priority: %s (condition %d) -> %s\n", s.Name, s.Condition, s.Crew)
        }
    }
}
```

## Roadmap

- Map-based segment inventory
- Tool and materials checklists
- Volunteer sign-up and reminders
