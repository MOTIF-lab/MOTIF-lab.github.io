---
title: "Cam2WZDx: turning existing dashcams into work zone sensors"
description: "A phone app that uses the dashcam a driver already has to check whether a listed work zone is really active and whether workers are present, then publishes the result as an open work zone data feed."
weight: 2
thumb: "/img/projects/th_cam2wzdx.jpg"
accent: "#e07b2a"
status: "active"
sponsor: ""           # TODO Hao: add a sponsor / funding source when there is one
role: "PI"
start: ""             # TODO Hao: add project start (YYYY-MM)
end: ""
team:
  - "Hao Zhou (PI)"
  # TODO Hao: add student contributors
artifacts:
  - 'Code: <a href="https://github.com/ai4mobility/Cam2WZDx" rel="noopener">github.com/ai4mobility/Cam2WZDx</a> (Apache-2.0): phone app, checking service and dashcam simulator'
  - 'Video: <a href="/video/cam2wzdx-intro.mp4">Cam2WZDx introduction</a> (1 min 45 s, MP4, 30 MB)'
---

<figure class="project-video">
  <video controls preload="metadata" playsinline poster="/img/projects/cam2wzdx/cam2wzdx-intro-poster.jpg">
    <source src="/video/cam2wzdx-intro.mp4" type="video/mp4">
    Your browser cannot play this video. <a href="/video/cam2wzdx-intro.mp4">Download it (MP4, 30 MB)</a>.
  </video>
  <figcaption><strong>Cam2WZDx in under two minutes.</strong> Scenes marked "Illustrative" are AI-generated, and the app screens are design mock-ups. The detection scene is real prototype output on recorded road footage from the CMU ROADWork dataset. Feed values are examples. The narration is synthetic.</figcaption>
</figure>

<details class="transcript">
<summary>Read the narration</summary>

Work zones change every day. But the feeds that navigation apps read often know only the plan, not what is really happening on site. Meanwhile, many vehicles already carry a dashcam: about one in five U.S. car owners has one, and they pass these work zones every day.

Cam2WZDx, developed by the MOTIF Lab at the University of South Florida, led by Dr. Hao Zhou, is designed to turn those existing dashcams into work zone sensors. It's a working prototype, tested so far on replayed road footage. From one car to a whole network: every car with the app could become an on-site check for the work zone feed.

For the driver, it's meant to be simple. Install the app, pair the dashcam once, and drive as usual. It's hands-free. When the car enters a work zone, the app takes several pictures from the dashcam, checks for cones, barriers, work equipment and workers, and sends one short status. On this recorded highway drive, it confirmed the work zone in all five pictures.

That status updates the Work Zone Data Exchange (WZDx) feed. The agency's record shows the plan. The verified record adds what the camera confirmed: whether work is active, whether workers are present, and when it was last checked. Navigation apps can then pass that back to every driver: slow down, workers present, or consider another route.

State DOTs can see which zones are really active. Road workers are safer, because drivers are warned when crews are present. And connected and automated vehicles get reliable work zone data.

It's advisory only: it never controls the vehicle, and the public feed carries no pictures and no driver ID. Cam2WZDx: turning existing dashcams into work zone sensors. Partner with us on a pilot.

</details>

## What it is

**Cam2WZDx** (short for "camera to Work Zone Data Exchange") uses the dashcam a driver already has to answer two questions about a listed work zone:

1. Is work really happening there now?
2. Are workers present?

A phone app reads a few pictures from the dashcam as the car drives through the zone. A checking service looks at them and publishes the answer as an open feed in **WZDx**, the national work zone data standard that navigation apps, 511 systems and connected vehicles already read.

Cam2WZDx is a **working research prototype**. So far it has been tested with a dashcam simulator and recorded road footage, not yet with a real dashcam on the road.

## Why it matters

Work zone feeds mostly list the plan: where the zone is, the planned dates, and which lanes are affected. They rarely say whether work has started or whether a crew is on site. In one large state work zone feed we checked in November 2026, only 38 of 2,966 work zone records said whether workers were present. Agencies cannot send staff to check every zone every day.

The cameras to check them are already on the road. About 1 in 5 U.S. car owners has a dashcam ([Nationwide Driving Behaviors survey, 2025](https://www.iamagazine.com/?p=27884)), and those cars pass work zones every day. Cam2WZDx is built to turn them into on-site checks, with no new hardware in the car.

## How it works

1. **Set up once.** The driver installs the app and pairs it with the dashcam over the dashcam's Wi-Fi. After that, the driver just drives. There is nothing to tap.
2. **Wait for a work zone.** The app follows the phone's GPS and the work zones listed in the agency's WZDx feed. It acts only when the car enters a listed zone, traveling in the zone's direction.
3. **Take a few pictures.** The app grabs about ten frames from the dashcam's live view.
4. **Check them.** A detector trained on the CMU ROADWork dataset looks for cones, barriers, arrow boards, work vehicles and workers. Each picture is a yes or a no. If at least three of the last five pictures show a work zone, the zone is marked active.
5. **Publish a short status.** The result goes into Cam2WZDx's own WZDx feed, linked to the agency's record. The agency's feed is never changed; the agency decides what to use.

**Works with the dashcam drivers already own.** Most consumer dashcams share their live view over Wi-Fi, but each brand does it a little differently. Cam2WZDx keeps a profile for each dashcam family (for example, Novatek-based models such as VIOFO, BlackVue, and Ambarella-based models). The app finds out which one is on the Wi-Fi and picks the best way to get pictures from it: a snapshot, a motion-JPEG stream, or a short H.264 clip. So far these profiles have been tested only against our dashcam simulator.

## What the feed adds

Below is one work zone record before and after a Cam2WZDx check (excerpts, example values).

**Before: the agency's record.** It lists the plan, but not whether work has started or whether workers are there.

```json
{
  "core_details": {
    "event_type": "work-zone",
    "road_names": ["Main St"],
    "direction": "northbound"
  },
  "start_date": "2026-12-01T12:00:00Z",
  "end_date": "2026-12-20T23:00:00Z",
  "is_start_date_verified": false,
  "vehicle_impact": "some-lanes-closed"
}
```

**After: the Cam2WZDx verification record.** It adds what the camera confirmed, and when.

```json
{
  "core_details": {
    "event_type": "work-zone",
    "road_names": ["Main St"],
    "direction": "northbound",
    "update_date": "2026-12-06T14:41:05Z"
  },
  "is_start_date_verified": true,
  "worker_presence": {
    "are_workers_present": true,
    "method": "camera-monitoring",
    "worker_presence_last_confirmed_date": "2026-12-06T14:41:00Z"
  },
  "cam2wzdx_verification": {
    "status": "ACTIVE",
    "votes": "5/5",
    "pass_count": 1,
    "advisory_only": true
  }
}
```

Two rules keep the feed honest:

- **"Not seen" is never published as "not present."** A camera can show that workers are there. It cannot prove that nobody is, because workers can be out of view or too small in the picture. So worker presence is written only when a worker was seen.
- **Every record is advisory.** Each one is marked as a research check, not a lane closure and not a driving instruction.

## Results so far

We ran the full chain (simulated dashcam, phone app, checking service, feed) on three recorded drives:

| Recorded drive | What the checker found | Result |
|---|---|---|
| Highway work zone (Pittsburgh) | Concrete barrier, striped panels, arrow board, work vehicle | Active: 5 of 5 votes |
| City street with a crew (Phoenix) | Work zone objects and workers | Active: 5 of 5 votes; workers seen |
| Street with no work zone (Jacksonville) | Nothing related to a work zone | Inactive: 0 of 5 votes |

These runs show that the chain works from end to end. They are not an accuracy test.

**What we learned.** Seeing that a zone is active is the easier part. Seeing workers on a highway is harder: the workers behind the barrier in the highway footage were only 15 to 28 pixels tall, and the detector missed them. On the city street, worker scores sat just above the cut-off. Improving worker detection is the next technical step.

## Privacy and safety

- **Advisory only.** The app never touches the vehicle's controls. Drivers keep their hands on the wheel.
- **A short status, not pictures.** The public feed carries no pictures and no driver or vehicle ID. Each pass gets a random ID, and the feed keeps one record per work zone with a count of passes.
- **Live checks, not a video archive.** Pictures are used to make the check. Next on the privacy list: blurring faces and license plates, and deleting each frame as soon as it is checked.

## Status and next steps

**Done (December 2026)**

- Android phone app, checking service and dashcam simulator, with automated tests
- Profiles for several dashcam families, with automatic detection
- End-to-end runs on recorded highway and city footage
- Code released as open source under the Apache-2.0 license

**Next**

- First test with a real dashcam and phone in a test vehicle
- Blur faces and plates, and delete frames right after checking
- Better worker detection on highways
- A small in-car unit with its own cellular link and GPS that reads the same dashcam, so no phone is needed

**Partner with us on a pilot.** We are looking for transportation agencies, fleet operators and dashcam makers who want to try Cam2WZDx on real work zones. Agency fleets are a natural place to start, because their vehicles drive past work zones every day. Contact the PI at [haozhou1@usf.edu](mailto:haozhou1@usf.edu).

## Connections

Cam2WZDx is the work zone check that complements [DoTPilot](/projects/dotpilot/): DoTPilot delivers agency work zone warnings to drivers, and Cam2WZDx helps make sure those warnings match what is on the road. It shares the "dashcams as road sensors" idea with the lab's [AI dashcam for post-hurricane damage assessment](/projects/ai-dashcam-hurricane/), and the low-cost, open, any-car approach of [Scale-CDA](/projects/scale-cda/). It sits in the lab's [AI for mobility](/research/ai-for-mobility/) research thread.

**Credits.** Road footage in the video and in the card image: the [CMU ROADWork dataset](https://www.cs.cmu.edu/~roadwork/) (Ghosh et al., ICCV 2025), ODC-By 1.0.
