# Automated Test Tool

# Automated Test Tool
Tuya IPC SDK automated test tool can easily run automated test tasks on the IPC SDK.

## Advantages

In the traditional tests, main process regression and other test tasks were repeatedly performed for IP cameras (IPC). For example, video images might be previewed consecutively 100 times in a single test. This was quite time-consuming.

To accelerate the test, you can integrate Tuya IPC SDK automated test tool. This allows users to run a series of test tasks within a few simple steps. During each test, integral execution logs are generated, and at the end of the test, test results are shown, including the total time consumption, success rate, error messages, and other helpful information.

## Preparation

Before the IPC SDK automated test tool is used, prepare an IPC that works properly and add the device to the target home.

The IPC SDK automated test tool serves the development as an extension of Tuya IPC SDK. Follow the instructions in [Fast Integration with IPC SDK for iOS](https://developer.tuya.com/en/docs/app-development/rapidintegration?id=Ka5vox7fnfscr) to integrate Tuya IPC SDK.

## Integration

1. Add the following code block to the Podfile:

    ```
    source 'https://github.com/tuya/TuyaPublicSpecs.git'
    ```

2. Add the dependency `ThingCameraAutomation` to the Podfile.

    ``` ruby
    pod 'ThingCameraAutomation'
    ```

## Usage

The following code block helps to navigate to the IPC SDK automated test tool:

```ObjC
// Imports the header file
#import <ThingCameraAutomation/ThingCameraAutomationPublicViewController.h>

// Navigates to the viewer controller for the use of the test tool.
ThingCameraAutomationPublicViewController *vc = [ThingCameraAutomationPublicViewController alloc] init];
[self.navigationController pushViewController:vc animated:YES];
```

## Concepts

| Term | Description |
| --- | --- |
| Task | The minimum running unit. It is an API call in most cases. For example, close a peer-to-peer (P2P) connection. |
| Task chain | Multiple tasks are combined to create a task chain. Two types of task chains are available: cyclic and non-cyclic. |
| Use case | Multiple task chains are combined to create a use case. The number of cycles can be set for each use case. This value will be passed to all cyclic task chains in a use case to specify the number of cycles in the cyclic task chains. |
| Program | Multiple use cases are combined to create a program. The number of cycles can be set for each program. This value will be passed to all use cases in a program, and finally to all cyclic task chains in the use cases to specify the number of cycles in the cyclic task chains. |

## Preview

<p align="left"><video src="https://images.tuyacn.com/content-platform/hestia/16316893953ab7b2799ef.mp4" width="250" style="max-width: 100%" controls></video></p>

## Page description

| Page | Description | Example |
| --- | --- | --- |
| Test programs | Displays all available automated test programs. Users can select a program to run it, or tap **Case** in the top-right corner of the page to view all available use cases. | <img alt="Programs" src="https://images.tuyacn.com/fe-static/docs/img/b30874c5-02ef-4da0-bd81-852c3c7d1284.png" width="250"> |
| Test program details | <ul><li> Displays details of an automated test program. Before running a use case, users can set the number of cycles for a program. Users can also tap a use case to view details, such as the procedure of the use case.</li><li> Tap **Execute** at the bottom of the program details page to sequentially run all use cases of the program.</li></ul> | <img alt="Program details" src="https://images.tuyacn.com/fe-static/docs/img/76474986-72ef-4d55-a7ba-20cf01dd1151.png" width="250"> |
| Use cases | Displays all available use cases. Users can tap a use case to view its details. | <img alt="Case details" src="https://images.tuyacn.com/fe-static/docs/img/274dbb79-ceb1-4eda-9c17-9e172c741e8c.png" width="250"> |
| Use case details | <ul><li> Displays details of a use case. The tasks included in the use case are visually displayed.</li><li> Before running the use case, you can set the number of cycles for the use case.</li><li> Tap **Execute** at the bottom of the use case details page to sequentially run all task chains of the use case.</li></ul> | <img alt="Execution logs" src="https://images.tuyacn.com/fe-static/docs/img/37496e78-537c-463b-a3b8-9023618091a0.png" width="250"> |
| View execution logs | Dynamically displays execution logs of all tasks, running status of use cases, current execution progress, and more test data. | <img alt="Test report" src="https://images.tuyacn.com/fe-static/docs/img/3aac3600-7054-4b60-87d6-855ac1d1a05e.jpeg" width="250"> |
| Test report | <ul><li> After a program or a use case is completed, the test result will be shown, such as the test results of all use cases and basic test information.</li><li> If test failures occur, the error codes and error messages of all failed use cases will be listed.</li><li> If a cyclic task chain failed, the results of the stability use case will also be displayed, including the total number of required cycles and the number of exceptions.</li><li> Click **Log** in the top-right corner of the page to share the execution logs.</li></ul> | <img alt="Test process" src="https://images.tuyacn.com/fe-static/docs/img/8683db9d-60cd-44bc-ac8f-e2c9582418e0.jpeg" width="250"> |

## Test process

The following flowchart shows the process of the preceding use case.

<img alt="Flowchart" src="https://images.tuyacn.com/fe-static/docs/img/57b0138d-3f13-4c72-beac-59183ff1584e.png" width="250">

* If one of the tasks of a non-cyclic chain failed, the system will end the current use case, and run the next use case or exit the non-cyclic chain.

* If one of the tasks of a cyclic chain failed, the system will end the current cycle and start the next cycle without affecting subsequent task chains.

* A use case is regarded as a failure as long as any of its tasks failed.