> Case Source Code https://github.com/aceld/kis-flow-usage/tree/main/6-flow_in_goroutines


![yuque_diagram (2)](https://github.com/aceld/kis-flow/assets/7778936/43019c2f-08b2-4df0-baed-ffa6e99716a7)


If you need to execute the same Flow concurrently in multiple Goroutines, you can use the `flow.Fork()` function to clone a memory-isolated but identically configured Flow instance. Then, you can compute and execute their respective data streams in different Goroutines.

> main.go
```go
package main

import (
	"context"
	"fmt"
	"github.com/aceld/kis-flow/file"
	"github.com/aceld/kis-flow/kis"
	"sync"
)

func main() {
	ctx := context.Background()
	// Get a WaitGroup
	var wg sync.WaitGroup

	// Load Configuration from file
	if err := file.ConfigImportYaml("conf/"); err != nil {
		panic(err)
	}

	// Get the flow
	flow1 := kis.Pool().GetFlow("CalStuAvgScore")
	if flow1 == nil {
		panic("flow1 is nil")
	}
	// Fork the flow
	flowClone1 := flow1.Fork(ctx)

	// Add to WaitGroup
	wg.Add(2)

	// Run Flow1
	go func() {
		defer wg.Done()
		// Submit a string
		_ = flow1.CommitRow(`{"stu_id":101, "score_1":100, "score_2":90, "score_3":80}`)
		// Submit a string
		_ = flow1.CommitRow(`{"stu_id":1001, "score_1":100, "score_2":70, "score_3":60}`)

		// Run the flow
		if err := flow1.Run(ctx); err != nil {
			fmt.Println("err: ", err)
		}
	}()

	// Run FlowClone1
	go func() {
		defer wg.Done()
		// Submit a string
		_ = flowClone1.CommitRow(`{"stu_id":201, "score_1":100, "score_2":90, "score_3":80}`)
		// Submit a string
		_ = flowClone1.CommitRow(`{"stu_id":2001, "score_1":100, "score_2":70, "score_3":60}`)

		if err := flowClone1.Run(ctx); err != nil {
			fmt.Println("err: ", err)
		}
	}()

	// Wait for Goroutines to finish
	wg.Wait()

	fmt.Println("All flows completed.")

	return
}

func init() {
	// Register functions
	kis.Pool().FaaS("VerifyStu", VerifyStu)
	kis.Pool().FaaS("AvgStuScore", AvgStuScore)
	kis.Pool().FaaS("PrintStuAvgScore", PrintStuAvgScore)
}
```


