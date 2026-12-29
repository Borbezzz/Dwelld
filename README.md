<h1 align="center">dwelld.</h1>

<p align="center">
  <strong>Your room remembers.</strong><br>
  Film a room when you move in. When you move out, compare both walkthroughs and export the evidence.
</p>

<p align="center">
  <a href="#run-locally"><strong>Run Dwelld locally ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="ios/README.md">Set up iPhone capture</a>
  &nbsp; · &nbsp;
  <a href="docs/technical-reference.md">Technical reference</a>
</p>

[![Dwelld home page with a sunlit bedroom and Start an inspection](docs/images/dwelld.jpg)](#moving-into-rosewood-flat)

<p align="center">
  <a href="#moving-into-rosewood-flat">Check-in</a> &nbsp; / &nbsp;
  <a href="#check-the-evidence">Review</a> &nbsp; / &nbsp;
  <a href="#moving-out">Check-out</a> &nbsp; / &nbsp;
  <a href="#share-a-property">Sharing</a> &nbsp; / &nbsp;
  <a href="#how-it-works">How it works</a> &nbsp; / &nbsp;
  <a href="#run-locally">Setup</a>
</p>

## Moving into Rosewood Flat

There’s a wooden chair by the bedroom window. Months from now, if someone asks what condition it was in when you arrived, you’ll want a close-up of the chair and a wider shot that shows where it stood.

Film the room slowly in good light. Pause on the furniture, walls and floor, then move closer to any marks. Keep people, personal documents and screens out of the recording.

Choose **Start an inspection**. Sign in or select **Create a profile**, then go to **Your spaces** → **Add a room**.

| 01 &nbsp; Name the room | 02 &nbsp; Preview the walkthrough |
| --- | --- |
| ![New room named Bedroom with Check-in / starting condition selected](docs/images/new-room.jpg) | ![Bedroom.webm ready for review with a video preview and Start inspection](docs/images/walkthrough.jpg) |
| Name the room **Bedroom** and keep **Check-in / starting condition** selected. Use this room again at check-out so Dwelld can compare both records. | Choose **Upload video**. Preview an MP4, MOV or WebM of up to two minutes and 100 MB. Select **Start inspection**. |

<details>
<summary><strong>Want to use your phone or capture a measured 3D room?</strong></summary>

On a laptop, open an HTTPS deployment that your phone can reach. Choose **Phone camera** → **Connect my phone** and scan the private QR code within ten minutes.

- **Use browser video instead** records an ordinary walkthrough. Allow camera access and keep the laptop page open.
- **Open Dwelld Capture** launches the [installed iOS companion](ios/README.md). A LiDAR-equipped iPhone or iPad running iOS 17 or later can capture room dimensions and place markers in 3D. Set the companion to the same deployment.

For an existing scan with a saved world map, **Continue this scan** lets the phone line up the new view with the earlier room. Independent scans have separate coordinate systems. [Export the original capture folder](docs/lidar-compact-upload.md) before deleting the app, since the compact upload leaves some files on the device.

</details>

## Check the evidence

Open the saved inspection from **History**. In this example the browser found **a chair, a bed and two potted plants**. Select the chair to go back to its frame. **Confirm** keeps the observation, **Dismiss** rejects it and **Undo** reopens the decision.

![The bedroom recording beside four detected objects, with the chair confirmed and three items waiting for review](docs/images/findings.jpg)

*These screenshots show the running web app with a local example property. The four-second clip repeats the [bedroom photo](public/room-hero.webp). We loaded the browser’s detections and extracted frames into a local test record. It is marked **partial** because Gemini damage analysis was unavailable and the last frame could not be extracted.*

<details>
<summary><strong>Mark a spot the automatic check missed</strong></summary>

Open **Add a damage marker to the selected source frame**, then choose **Add damage marker**. Click the spot, describe what you can see and select a related object if there is one. Choose **Save damage marker** to keep it for review.

<p align="center">
  <img src="docs/images/chair-mark.jpg" width="520" alt="The manual marker editor with a red point on the chair back, blue object outlines and an unsaved example note">
</p>

The red point shows where to look on the chair. This example stops before saving the note or making a damage claim.

</details>

## Moving out

Open **Bedroom** again and choose **New scan**. Film from the same angles so you can compare the same surfaces. If the chair is hidden in the second video, its condition is still unknown.

| 01 &nbsp; Choose the earlier inspection | 02 &nbsp; Keep a copy |
| --- | --- |
| ![Check-out form for Bedroom with an earlier check-in selected under Compare against](docs/images/baseline.jpg) | ![The example check-in report with the furniture inventory, review decisions and PDF and JSON controls](docs/images/export.jpg) |
| Choose **Check-out / compare condition**. Under **Compare against**, select the check-in date. Record or upload the new walkthrough. Review suggested changes against both recordings. | Open either inspection and choose **Export report**. Use **Print / save PDF** for a readable copy or **Download JSON** for the structured record. Evidence links in JSON still require sign-in. |

<details>
<summary><strong>Check whether the saved files have changed</strong></summary>

The report checks the latest **Evidence seal**. Choose **Verify again** to repeat the check. Here all four sealed files still match. Verification covers the listed file contents. It cannot establish when a scene was filmed, whether a finding is correct or who caused damage.

![The report verifies four evidence files and shows the seal time, file fingerprints and Verify again button](docs/images/evidence-seal.jpg)

[Read about the seal and its limits](docs/technical-reference.md#evidence-seal-tamper-evident-ledger).

</details>

## Share a property

In **Your spaces**, enter a property name and choose **Create space**. Use the property menu beside each room to put it in **Rosewood Flat**. Check the room list first, since an invitation gives access to the whole property.

![Property sharing form with an example landlord email address, role selector and Create invite](docs/images/invite.jpg)

Choose **Share**, enter the tenant’s or landlord’s email and select their role. **Create invite** gives you a one-use link to send privately. It expires in seven days. The recipient signs in with the matching address and can view the shared records and add their own inspections.

> [!IMPORTANT]
> Dwelld does not verify mailbox ownership. Check the recipient before sending the link. Only share footage you have permission to share.

## How it works

1. **Find objects.** [YOLO11n](public/models/README.md) runs in the browser on sampled video frames. Dwelld saves the recording in MongoDB GridFS. The server extracts evidence frames with FFmpeg.
2. **Check for damage.** Gemini examines the frames and a second pass reviews suggested damage. Some findings can be confirmed or dismissed automatically. Check the original footage, particularly when an inspection is marked **partial**.
3. **Find the record later.** Open **Find something in your records** to search saved findings by keyword, meaning or photo content. [Atlas Search and Vector Search](docs/technical-reference.md#search-and-questions-about-records) support retrieval. Answers link back to the inspections they draw on.

## Run locally

Use Node.js 22 or newer and npm. Set up a MongoDB Atlas database and allow your development machine to connect. For video inspections, you also need a Google Gen AI key and a model available to your project.

```sh
npm ci
cp .env.example .env.local
openssl rand -base64 32
```

In `.env.local`, set `MONGODB_URI` and use the generated value for `BETTER_AUTH_SECRET`. Keep `BETTER_AUTH_URL=http://localhost:3001`. Set `GEMINI_API_KEY` and check `GEMINI_MODEL` before starting an inspection. Keep credentials server-side.

```sh
npm run dev -- --port 3001
```

Open [localhost:3001](http://localhost:3001). You can create a profile and organise rooms without a Gemini key. Starting an uploaded video inspection requires one.

<details>
<summary><strong>Enable search and run checks</strong></summary>

With Atlas index-management permissions, submit the [search definitions](scripts/setup-search-indexes.cjs). Wait for the four indexes to become queryable. Add `VOYAGE_API_KEY` for photo search and reranking.

```sh
node --env-file=.env.local scripts/setup-search-indexes.cjs
```

Use the [search lab](http://localhost:3001/search) to inspect index status and **Prepare my findings** for existing records.

```sh
npm run lint
npm test
npm run build
```

</details>

[Configuration](docs/technical-reference.md#environment-variables) · [Architecture](docs/technical-reference.md#system-architecture) · [Pages and APIs](docs/technical-reference.md#pages-and-apis) · [Deployment](docs/technical-reference.md#deployment-and-operations) · [Troubleshooting](docs/technical-reference.md#verification-and-troubleshooting) · [Model licences](docs/technical-reference.md#models-licensing-and-documentation)
