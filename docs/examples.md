# Examples

This document shows what a preflight action looks like when it is implemented with the Go SDK of PreflightKit.

Both examples are part of the [scaffold extension](https://github.com/steadybit/extension-scaffold), where you can run them and send requests to them with the `README.http` file:

- [Maintenance window check](https://github.com/steadybit/extension-scaffold/blob/main/extpreflight/maintenance_window.go): the smallest useful preflight. It decides on a configured time window and the clock. It is shown below.
- [Change ticket check](https://github.com/steadybit/extension-scaffold/blob/main/extpreflight/change_ticket.go): reads an experiment property, asks a change system, writes a property back to the experiment run and stops a running experiment.

## Structure of a preflight action

A preflight action is a Go struct that implements the interface `preflight_kit_sdk.Preflight[T]`. `T` is the type of the state that the preflight keeps between its calls. The extension itself keeps nothing in memory: Steadybit sends the state returned by one call along with the next call.

```go
package extpreflight

import (
	"context"
	"fmt"
	"time"

	"github.com/steadybit/extension-kit/extbuild"
	"github.com/steadybit/extension-kit/extutil"
	"github.com/steadybit/preflight-kit/go/preflight_kit_api"
	"github.com/steadybit/preflight-kit/go/preflight_kit_sdk/v2"
)

// MaintenanceWindowPreflight only lets experiments run between 20:00 and 06:00 UTC.
type MaintenanceWindowPreflight struct {
}

// MaintenanceWindowPreflightState is empty: this preflight does not need to remember anything
// between the start and the status call.
type MaintenanceWindowPreflightState struct {
}

// Make sure the preflight implements all required interfaces
var _ preflight_kit_sdk.Preflight[MaintenanceWindowPreflightState] = (*MaintenanceWindowPreflight)(nil)

func NewMaintenanceWindowPreflight() *MaintenanceWindowPreflight {
	return &MaintenanceWindowPreflight{}
}

func (p *MaintenanceWindowPreflight) NewEmptyState() MaintenanceWindowPreflightState {
	return MaintenanceWindowPreflightState{}
}

func (p *MaintenanceWindowPreflight) Describe() preflight_kit_api.PreflightDescription {
	return preflight_kit_api.PreflightDescription{
		Id:          "com.example.preflights.maintenance-window",
		Version:     extbuild.GetSemverVersionStringOrUnknown(),
		Label:       "Maintenance window check",
		Description: "Lets experiments run only inside the maintenance window.",
		// The attributes of the experiment's targets that Steadybit should send along.
		TargetAttributeIncludes: []string{},
		Start:                   preflight_kit_api.MutatingEndpointReference{},
		Status: preflight_kit_api.MutatingEndpointReferenceWithCallInterval{
			CallInterval: extutil.Ptr("1s"),
		},
	}
}

// Start receives the experiment run in the request. It must answer within a few seconds.
// There is nothing to prepare here, the decision is made in Status.
func (p *MaintenanceWindowPreflight) Start(_ context.Context, _ *MaintenanceWindowPreflightState, _ preflight_kit_api.StartPreflightRequestBody) (*preflight_kit_api.StartResult, error) {
	return &preflight_kit_api.StartResult{}, nil
}

// Status decides. Steadybit calls it until the result says `Completed: true`.
func (p *MaintenanceWindowPreflight) Status(_ context.Context, _ *MaintenanceWindowPreflightState) (*preflight_kit_api.StatusResult, error) {
	now := time.Now().UTC()
	if now.Hour() >= 20 || now.Hour() < 6 {
		return &preflight_kit_api.StatusResult{Completed: true}, nil
	}

	// An error in the result with the status failed means: the check worked, and the answer is no.
	// Returning a Go error instead means a technical problem, and Steadybit shows the preflight as errored.
	return &preflight_kit_api.StatusResult{
		Completed: true,
		Error: &preflight_kit_api.PreflightKitError{
			Title:  "Outside maintenance window",
			Detail: extutil.Ptr(fmt.Sprintf("Experiments may run between 20:00 and 06:00 (UTC). It is %s now.", now.Format("15:04"))),
			Status: extutil.Ptr(preflight_kit_api.Failed),
		},
	}, nil
}
```

The version in the scaffold extension reads the window and its timezone from the configuration.

## Beyond the basics

The change ticket check in the scaffold extension shows what else a preflight can do:

- **Read the experiment run:** `request.ExperimentExecution` in `Start` carries the name, steps, targets, properties and who started the run.
- **Keep state:** change the state in `Start`, and `Status` receives it.
- **Write back:** return `Modifications` to set a property of the experiment run. The property must exist in Steadybit and be editable in the experiment run.
- **Add a summary:** return a `Summary` that Steadybit shows with the preflight in the experiment run.
- **Stop a running experiment:** with the trigger "While the experiment is running", Steadybit starts a new execution of the preflight at every interval. A failed result cancels the experiment.
- **Clean up:** implement `preflight_kit_sdk.PreflightWithCancel` and declare a cancel endpoint if the preflight has something to release.
