[← Bon Andre Opina](../README.md) &nbsp; · &nbsp; [ParcelPath source](https://github.com/Boniqx/full-stack-lab/tree/main/apps/parcelpath)

# ParcelPath

**Courier dispatch** · Next.js, React, TypeScript, Leaflet

I built a delivery queue, workload view and map around the same set of Metro Cebu deliveries. Selecting a job focuses the map on the pickup and destination, so the dispatcher can compare routes and courier availability in one view.

### One courier, two open jobs

A courier with a two-job limit can take a second parcel. If someone tries to assign a third, the API checks the latest workload and rejects it. That check matters when two dispatchers are looking at different snapshots of the same queue.

The API also enforces the order of events. A parcel has to be picked up before it can be marked delivered. Completing the delivery releases a slot on the courier’s roster.

The demo uses fictional deliveries and approximate locations. The map shows pickup and destination points, with no live GPS tracking.
