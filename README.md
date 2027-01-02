<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.webp">
  <img src="assets/hero.webp" width="100%" alt="Hardik Dudhat | Embedded systems and software verification">
</picture>

I build embedded systems, automate software tests and check AI outputs against source data. My master’s thesis at Hochschule Bremerhaven focused on measuring objects with stereo vision.

**[Portfolio ↗](https://dudhathardik.github.io/)** · [Testing & AI](https://dudhathardik.github.io/#testing) · [LinkedIn](https://www.linkedin.com/in/hardik-dudhat/) · [Selected projects](#selected-projects) · [My path](#my-path) · [Open source](#open-source) · [Project evidence](evidence.md)

## Testing and applied AI

- **Test automation at TUM** — I integrated PHPUnit and Codeception tests into GitLab CI, cutting manual testing effort by about half.
- **Embedded verification** — I traced 69 spacecraft software requirements to code and tests, including a [recovery test after a corrupt command](https://github.com/dudhathardik/ecss-pus-flight-software/blob/main/tests/integration/test_robustness.py).
- **Browser testing** — I used Playwright to [verify form filling in Chromium](https://github.com/dudhathardik/jobpipe/blob/main/tests/test_autofill_browser.py) and check that the form stays unsubmitted.
- **AI-assisted writing** — In jobpipe, I give the model source facts and ask it to cite the original résumé bullet for each rewrite. [Automated checks](https://github.com/dudhathardik/jobpipe/blob/main/tests/test_doc_claims.py) flag unsupported skills, exaggerated experience and altered figures for human review.

## Selected projects

### [3D object measurement](https://github.com/dudhathardik/object_dimension_measurement)

[<img src="assets/vision.webp" width="100%" alt="Thesis results. Depth error fell from 13.93 cm to 1.64 cm with MAD filtering. Width MAE fell from 0.96 cm to 0.68 cm with perspective correction.">](https://github.com/dudhathardik/object_dimension_measurement#results)

I used YOLO11 to isolate each object in a ZED X point cloud on a Jetson AGX Orin. I compared the measurements against known dimensions across **five objects and 120 frames per object**. Filtering depth outliers reduced depth error from **13.93 cm to 1.64 cm**.

[Measurement pipeline](https://github.com/dudhathardik/object_dimension_measurement/tree/main/Segmentation) · [How I evaluated it](evidence.md#stereo-vision) · [Thesis results](https://github.com/dudhathardik/object_dimension_measurement#results)

### [Spacecraft software simulator](https://github.com/dudhathardik/ecss-pus-flight-software)

[<img src="assets/flight.webp" width="100%" alt="C99 telecommand and telemetry project with 69 traced requirements, 98 unit tests, 43 functional tests and 99.5% statement coverage.">](https://github.com/dudhathardik/ecss-pus-flight-software/blob/main/docs/traceability.md)

I built a C99 on-board software core that handles telecommands, sends telemetry and controls a heater. A host simulator lets me test the packet exchange over TCP. The verification suite covers **69 requirements** with 98 unit tests and 43 functional tests.

[CI results](https://github.com/dudhathardik/ecss-pus-flight-software/actions/workflows/ci.yml) · [Verification graph](evidence.md#flight-software) · [Requirements and tests](https://github.com/dudhathardik/ecss-pus-flight-software/blob/main/docs/traceability.md) · [Verification plan](https://github.com/dudhathardik/ecss-pus-flight-software/blob/main/docs/SVP.md)

### [Cart-pendulum control](https://github.com/dudhathardik/cart-pendulum-control)

[<img src="assets/control.webp" width="100%" alt="Cart-pendulum test stand and a summary of 9,696 matching controller outputs.">](https://github.com/dudhathardik/cart-pendulum-control/blob/main/docs/VALIDATION.md)

Our university team built a test stand to study how a crane can move a load while limiting swing. I worked on the Xilinx hardware integration and the Java operator interface. The combined project matches **9,696 reference outputs** across four controller variants.

[Controller graph](evidence.md#cart-pendulum) · [Validation results](https://github.com/dudhathardik/cart-pendulum-control/blob/main/docs/VALIDATION.md) · [Team and source credits](https://github.com/dudhathardik/cart-pendulum-control/blob/main/docs/PROVENANCE.md)

### [Expense App](https://github.com/dudhathardik/Expense_App)

I built a Flutter app that groups transactions by day and shows each day's share of weekly spending. In landscape mode, users can switch between the chart and the transaction list.

[Weekly chart code](https://github.com/dudhathardik/Expense_App/blob/master/lib/widget/chart.dart) · [Transaction entry](https://github.com/dudhathardik/Expense_App/blob/master/lib/widget/new_Transaction.dart)

### [jobpipe](https://github.com/dudhathardik/jobpipe)

I built a local dashboard for job discovery, application tracking and tailored résumés. [Explore the project](https://dudhathardik.github.io/#jobpipe)

## My path

- **2016–2020 · Gujarat Technological University** — I studied electrical engineering and power electronics.
- **2020–2022 · Durvasa Info Tech, Surat** — I shipped more than eight Flutter apps for Android and iOS, including payment and authentication features.
- **2023–2026 · Hochschule Bremerhaven** — During my M.Sc. in Embedded Systems Design, I measured floor heights with an ATmega32 and an accelerometer, worked on crane control and built my stereo vision pipeline.
- **From 2024 · Koinon, Technical University of Munich** — I developed a module that calculates teaching workloads. Automated tests in GitLab CI cut manual testing effort by about half.
- **2026 · Personal engineering project** — I built a C99 spacecraft software simulator and linked each requirement to its implementation and tests.
- **January 2027 · jobpipe** — I published a Python and Flask dashboard for reviewing job opportunities and managing applications.

## Open source

[My merged pull requests](https://github.com/search?q=author%3Adudhathardik+is%3Apr+is%3Amerged&type=pullrequests)

- **[AI German tutor](https://github.com/Dvaghani/deutsch-sprechen-ai/pull/1)** — I added 21 A2 lessons to a speaking tutor and [expanded the accepted answers](https://github.com/Dvaghani/deutsch-sprechen-ai/pull/2) to cover natural variations in German word order.
- **[HomeoCareX](https://github.com/HomeoCareX/HomeoCareX/pull/3)** — I added PDF prescription generation and [CSV export](https://github.com/HomeoCareX/HomeoCareX/pull/2) to a clinic management system.

## Tools I use

| Work | Tools |
| --- | --- |
| Embedded systems | C, ARM Linux, ATmega32, Xilinx Zynq, UART, MATLAB, Simulink |
| Computer vision | Python, YOLO11, OpenCV, CUDA, ZED SDK, NVIDIA Jetson |
| Software verification | pytest, Playwright, gcov, cppcheck, PHPUnit, Codeception, GitLab CI, GitHub Actions |
| Applied AI | Claude, Gemini, prompt design, structured outputs, source attribution and claim verification |
| Applications | Java, PHP, REST APIs, MySQL, Flutter, Dart |

[Portfolio](https://dudhathardik.github.io/) · [All repositories](https://github.com/dudhathardik?tab=repositories) · [LinkedIn](https://www.linkedin.com/in/hardik-dudhat/)
