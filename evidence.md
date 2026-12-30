# Project evidence

[Back to my profile](README.md) · [Stereo vision](#stereo-vision) · [Flight software](#flight-software) · [Cart-pendulum](#cart-pendulum)

## Stereo vision

The ZED X camera gives each pixel a 3D coordinate. I use a YOLO11 mask to select the points that belong to an object, then filter out depth readings that lie far from the median. I also correct width and height for the viewing angle.

| Evaluation | Before | After |
| --- | ---: | ---: |
| Depth error with median absolute deviation filtering | 13.93 cm | 1.64 cm |
| Width mean absolute error with perspective correction | 0.96 cm | 0.68 cm |

The values come from the [thesis results in the project README](https://github.com/dudhathardik/object_dimension_measurement#results). The two rows measure different effects. [Explore the measurement pipeline](https://github.com/dudhathardik/object_dimension_measurement/tree/main/Segmentation).

## Flight software

![Requirements by section, from the traceability matrix](assets/requirements.png)

The graph counts requirements in each section of the [traceability matrix](https://github.com/dudhathardik/ecss-pus-flight-software/blob/ca8f36854398eac01df28f718d4df86efe3598b4/docs/traceability.md). Each of the 69 requirements links to implementation code and one or more tests. Across the matrix there are 141 distinct test cases.

For example, the packet error control requirement **SWREQ-CRC-020** connects the incoming packet check to a unit test for corrupted packets and two functional tests. [See the requirement and its tests](https://github.com/dudhathardik/ecss-pus-flight-software/blob/main/docs/traceability.md#5-packet-error-control).

The [verification workflow](https://github.com/dudhathardik/ecss-pus-flight-software/actions/runs/35582621798) passed the build, static analysis, coverage, traceability and functional tests. The GCC and Clang jobs passed too.

## Cart-pendulum

![Position controller reference outputs for 1,320 samples alongside the university test stand](assets/controller-trace.png)

The graph plots the `expected_force` column from the [position controller reference CSV](https://github.com/dudhathardik/cart-pendulum-control/blob/fd83c036fd2333ae344e12314a2c992718a49aa3/tests/vectors/position_deployed.csv). These are raw software outputs captured on a host computer. The test stand photo shows the hardware used in the university project.

The regression suite compares each output from the shared controller against its reference. All 15 tests passed, including the four comparisons below.

| Controller | Deployed C | Software-in-the-loop |
| --- | ---: | ---: |
| Position | 1,320 | 1,320 |
| Speed | 3,528 | 3,528 |
| **Total** | **4,848** | **4,848** |

[Regression tests](https://github.com/dudhathardik/cart-pendulum-control/blob/main/tests/test_controllers.py) · [Data provenance](https://github.com/dudhathardik/cart-pendulum-control/blob/main/tests/vectors/provenance.json) · [Team credits](https://github.com/dudhathardik/cart-pendulum-control/blob/main/docs/PROVENANCE.md)
