# Document Capture & Async Analysis

A browser workflow for capturing assessment pages, preparing an ordered image batch, and following its analysis through an existing portal.

**Problem.** A phone capture flow has to handle different camera shapes, page order, slow uploads, and analysis that continues after the upload finishes. Those stages also need to agree with the portal’s view of the work.

**What I built.** A Next.js and TypeScript client with camera capture, file uploads, manual cropping and rotation, touch and mouse reordering, upload progress, and asynchronous job tracking.

![Simplified architecture of the document capture client and its external services](assets/document-capture-architecture.svg)

**Engineering decisions.**

- **Keep the capture consistent with the preview.** Preview and capture share the same portrait framing calculation. Camera startup tries progressively simpler constraints to accommodate different devices, and users can crop or rotate the result before submitting it.
- **Represent upload and processing separately.** The client submits a batch, receives a job identifier, and polls explicit queued, processing, completed, and failed states. Upload progress and analysis progress have separate UI state.
- **Define who owns a failure.** An in-flight lock prevents repeated clicks from starting overlapping submissions. The client reports a submission failure to the portal and retains the selected images. Once the backend accepts the work, a later polling error does not overwrite the backend’s portal outcome.

**Scope.** This case study covers the capture client and its service integrations. The analysis engine is a separate dependency. The description is based on source inspection; source code and customer data remain private.

**Stack:** TypeScript · React · Next.js · browser camera and Canvas APIs · OpenCV.js assistance · asynchronous HTTP integration
