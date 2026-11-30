# 0002 - Asynchronous power actions with tasks

## Status

Accepted. Replaces the first decision of [0001](0001-synchronous-power-actions.md). The bearer token and `problem+json` decisions of 0001 still apply.

## Context

0001 made power actions synchronous and listed asynchronous operations as a rejected alternative that could be added later. The proof of concept proposal in pull request #2 showed that both hypervisors already hand back a task (a Proxmox UPID, a WMI job), so a synchronous call holds a request open and hides a failure that happens after the hypervisor accepted the action. No microservice implements the contract yet, so changing it now costs nothing.

## Decision

- `startVirtualMachine`, `shutdownVirtualMachine` and `powerOffVirtualMachine` return `202` with a `Task` as soon as the hypervisor accepts the action.
- `GET /tasks/{taskId}` (`getTask`) returns the task state: `pending`, `running`, `succeeded` or `failed`. A failed task carries a `Problem`.
- Task identifiers are opaque strings chosen by the microservice, like VM identifiers.
- Inventory keeps the paths, the paging and the full VM fields of 0.2.0. Power state is still read with `getVirtualMachine`.
- Action endpoints also document `400` for an invalid identifier.

## Rejected alternatives

- Keep synchronous actions: simple, but a slow hypervisor holds the request until its timeout and the caller cannot tell accepted from done.
- Return `200` or `202` depending on the hypervisor: callers would need both code paths.
- Pass node and guest type in the start request (pull request #2 rejected this too): the caller would supply routing details the microservice must resolve itself.

## Trade-offs

Each microservice must keep recent tasks for a limited time. An expired task returns `404`, and the caller then checks the machine with `getVirtualMachine`. Contract version goes to 0.3.0 because the response of the three actions changes.
