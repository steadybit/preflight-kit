# Examples

This document shows what a preflight action looks like when it is implemented with the Go SDK of PreflightKit.

## Structure of a preflight action

A preflight action is a Go struct that implements the interface `preflight_kit_sdk.Preflight[T]`. `T` is the type of the state that the preflight keeps between its calls. The extension itself keeps nothing in memory: Steadybit sends the state returned by one call along with the next call.

```go
package mypreflight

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

A real check would read the window and its timezone from the extension's configuration.

## Reading the experiment run and keeping state

Only `Start` receives the experiment run. `Status` receives only the state. So when the decision in `Status` depends on the run, `Start` puts what it needs into the state. Steadybit sends the state back with every status call.

This example reads the experiment property `changeTicket` in `Start`, and `Status` decides on it. The property must exist in Steadybit, under Settings > Properties.

```go
package mypreflight

import (
	"context"
	"fmt"
	"strings"

	"github.com/steadybit/extension-kit/extbuild"
	"github.com/steadybit/extension-kit/extutil"
	"github.com/steadybit/preflight-kit/go/preflight_kit_api"
	"github.com/steadybit/preflight-kit/go/preflight_kit_sdk/v2"
)

// ChangeTicketPreflight only lets experiments run that carry a change ticket.
type ChangeTicketPreflight struct {
}

// ChangeTicketPreflightState is what the preflight remembers between the start and the status
// calls. Only exported fields are part of the state.
type ChangeTicketPreflightState struct {
	TicketId string
}

var _ preflight_kit_sdk.Preflight[ChangeTicketPreflightState] = (*ChangeTicketPreflight)(nil)

func NewChangeTicketPreflight() *ChangeTicketPreflight {
	return &ChangeTicketPreflight{}
}

func (p *ChangeTicketPreflight) NewEmptyState() ChangeTicketPreflightState {
	return ChangeTicketPreflightState{}
}

func (p *ChangeTicketPreflight) Describe() preflight_kit_api.PreflightDescription {
	return preflight_kit_api.PreflightDescription{
		Id:                      "com.example.preflights.change-ticket",
		Version:                 extbuild.GetSemverVersionStringOrUnknown(),
		Label:                   "Change ticket check",
		Description:             "Lets experiments run only with a change ticket.",
		TargetAttributeIncludes: []string{},
		Start:                   preflight_kit_api.MutatingEndpointReference{},
		Status: preflight_kit_api.MutatingEndpointReferenceWithCallInterval{
			CallInterval: extutil.Ptr("1s"),
		},
	}
}

// Start reads the property from the experiment run and writes it to the state.
func (p *ChangeTicketPreflight) Start(_ context.Context, state *ChangeTicketPreflightState, request preflight_kit_api.StartPreflightRequestBody) (*preflight_kit_api.StartResult, error) {
	if properties := request.ExperimentExecution.Properties; properties != nil {
		if value, ok := (*properties)["changeTicket"]; ok && value != nil {
			state.TicketId = strings.TrimSpace(fmt.Sprint(value))
		}
	}
	return &preflight_kit_api.StartResult{}, nil
}

// Status reads the ticket from the state. The experiment run is not part of this call.
func (p *ChangeTicketPreflight) Status(_ context.Context, state *ChangeTicketPreflightState) (*preflight_kit_api.StatusResult, error) {
	if state.TicketId == "" {
		return &preflight_kit_api.StatusResult{
			Completed: true,
			Error: &preflight_kit_api.PreflightKitError{
				Title:  "No change ticket",
				Detail: extutil.Ptr("Set the property \"changeTicket\" of the experiment to a change ticket."),
				Status: extutil.Ptr(preflight_kit_api.Failed),
			},
		}, nil
	}

	// A real check would look the ticket up in your change system here.
	return &preflight_kit_api.StatusResult{
		Completed: true,
		Summary: &preflight_kit_api.Summary{
			Level: preflight_kit_api.SummaryLevelInfo,
			Text:  fmt.Sprintf("Change ticket %s is set.", state.TicketId),
		},
	}, nil
}
```

## Beyond the basics

A preflight can do more than answer yes or no:

- **Read more of the experiment run:** besides the properties, `request.ExperimentExecution` in `Start` carries the name, steps, targets and who started the run.
- **Write back:** return `Modifications` to set a property of the experiment run. The property must exist in Steadybit and be editable in the experiment run.
- **Add a summary:** return a `Summary` that Steadybit shows with the preflight in the experiment run.
- **Stop a running experiment:** with the trigger "While the experiment is running", Steadybit starts a new execution of the preflight at every interval. A failed result cancels the experiment.
- **Clean up:** implement `preflight_kit_sdk.PreflightWithCancel` if the preflight has something to release. The SDK then declares the cancel endpoint for you.
