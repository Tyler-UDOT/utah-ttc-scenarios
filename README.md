# Utah ATSSA Traffic Control Simulator — Public Scenarios Library

This public repository hosts admin-reviewed, instructor-created JSON scenarios for the **Utah ATSSA Traffic Control Simulator** (`2009 Utah MUTCD 3-30-12`).

## How to Publish a Reviewed Scenario
1. Open the instructor's `.json` submission inside **Instructor Studio (`instructor.html`)** using **Open / Review JSON** (enter the password if it is an AES-GCM encrypted Exam-Only file).
2. Verify it passes the **2009 Utah MUTCD Pre-Export Validator** and inspect it in 2D / 3D Driver POV.
3. Upload the approved `.json` file into the [`scenarios/`](./scenarios) folder of this repository.
4. The student simulator automatically discovers and caches all `.json` files in `scenarios/` on launch (with graceful offline fallback for air-gapped LMS environments).
