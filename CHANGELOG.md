# Change Log

## TBC
* `CumulocityInputHandler.measurementConsumed(Measurement)` has been added. Blocks that listen for `Measurement` events with their own listeners, rather than through `CumulocityInputHandler.createListeners`, should call it for each `Measurement` they use, otherwise the microservice's metrics report the `Measurement` as not used by any block.

* Blocks can now set `@$blockCategory` to `AI/ML` to appear in the new **AI/ML** section of the model editor's palette, which is shown after **Calculation**. See [Allowed categories](doc/020-NamingAndDoc.md#allowed-categories) for the full list.

* The ONNX block now loads its ONNX model when the analytic model is validated, rather than on the first input. In a test, a model that names an ONNX file that is missing from `onnxModelDir`, is corrupt, or has an input or output that is not a tensor now fails when it is created, with a message that gives the reason. A model with a sequence or map output previously crashed the correlator.

* The ONNX block now loads each ONNX model file once, and shares the loaded copy between all the devices and all the analytic models that use the file. Previously it loaded a copy for each device. A file that is replaced in `onnxModelDir` is loaded again by the next analytic model that is created; analytic models that are already running keep the copy they were created with.

* The ONNX block no longer reports a failed run of its ONNX model in an `error` property of its output. A failed run, or one that does not finish within the time limit, now fails the analytic model, with a message that gives the reason. An input pulse that does not have a property for every input of the ONNX model is not a failed run: the block does not run the ONNX model and sends no output. This is a **breaking change** for a test that checks the `error` property. The time limit is 1 second by default; a test can change it by starting the correlator with `-DanalyticsBuilder.onnx.timeoutSecs=<seconds>`.

## 27.260.0
* Log messages from custom blocks are shown on the **Logs** page of the Streaming Analytics application and in the logs pane of the model editor if they start with the prefix returned by `BlockBase.getLogPrefix()`. See [Logging from blocks](doc/045-Logging.md) for details.

## 27.239.0
* `TimerHandle.id` is now an `integer` rather than a `string`, and is private. Use `TimerHandle.hasTimer()` to test whether a handle refers to a timer. This is a **breaking change** for any block that reads `id` directly.
* `BlockBase.cancelTimer()` no longer throws `IllegalArgumentException` when the handle does not refer to a pending timer, because it was already cancelled or triggered, or because it is empty. The request is ignored instead. A block which relied on catching that exception must be updated.

## 27.209.0
* The Expression block now supports a ternary conditional operator: `<condition> ? <trueValue> : <falseValue>`. `<condition>` must be of type `boolean`, and `<trueValue>` and `<falseValue>` must be of the same type; only the branch selected by `<condition>` is evaluated.

## 27.180.0
* The ONNX block's `ONNX model name` parameter now requires an explicit `.onnx` or `.zip` file extension; `<modelName>.onnx` looks for a standalone `<modelName>.onnx` file directly, while `<modelName>.zip` extracts the zip archive and looks for `<modelName>.onnx` inside. Previously, `<modelName>`, `<modelName>.onnx` and `<modelName>.zip` were always resolved by extracting a `<modelName>.zip` archive and looking for `<modelName>.onnx` inside. This is a **breaking change** for existing models that omit the file extension, or that use a `.onnx` extension but have only a `.zip` binary uploaded to the Cumulocity Files repository (the plugin now looks for a standalone `.onnx` binary instead). To migrate, ensure that the file extension in Analytics Builder models matches the uploaded file.

## 27.160.0
* The ONNX block has been moved out of `testframework/resources/analyticsbuilder-blocks.cdp` into its own CDP, `testframework/resources/analyticsbuilder-onnx-block.cdp` (amd64 only), so that the default product blocks remain usable on non-amd64 platforms. If your tests use the ONNX block, you must now also inject `analyticsbuilder-onnx-block.cdp`.

## 27.62.0
* To improve end-to-end test coverage for Analytics Builder models, the default product blocks are now published and available at `testframework/resources/analyticsbuilder-blocks.cdp`.

## 27.23.0
* Add @$isPreviewBlock annotation, which will suppress visibility of a block unless preview blocks are enabled by the user.

## 26.260.0
* `CumulocityInputHandler.createListeners` has been enhanced to dynamically detect changes in the group hierarchy. This includes detecting the addition, deletion, or update of devices and assets, as well as structural changes within groups. This enhancement ensures consistent behavior, simplifies maintenance, prevents listener leaks, and aligns with updated best practices. See [Monitoring Device Hierarchy with CumulocityInputHandler](doc/153-MigrateInputBlocksToMonitorDeviceHierarchy.md) for more details.

## 26.95.0
* The Analytics Builder Block SDK is no longer supported natively on Windows environments. For Windows users, we recommend switching to a WSL-based (Windows Subsystem for Linux) environment using Debian. You may wish to use the [Apama Extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ApamaCommunity.apama-extensions) for block development. 

## 25.298.0
* HTTPOutput Sample block works correctly in partitioned model.

## 25.90.0
* The Analytics Builder Block SDK is now processing the input events with timestamp 0.0.

## 24.0.0
* The Analytics Builder Block SDK is now moving to a continuous delivery (CD) model.

## 10.18.1.0
* .git and .github subdirectories are now skipped when building extensions. See [Building a block into an extension](doc/030-BuildingExtensions.md) for more details.

## 10.18.0.0
* Cumulocity input blocks can now receive from assets (and from their child devices). Existing input blocks may need to be updated to enable receiving from assets. See [Update Cumulocity input blocks to receive from assets](doc/151-MigrateInputBlocksForAssetInput.md) for more details.

## 10.17.0.0
* The version 1 API for writing input and output blocks has been removed. Existing blocks that use the version 1 API must be migrated to use the version 2 API. See [Migrating input and output blocks to the version 2 API](doc/150-MigrateInputOutputBlocks.md) for more details.

## 10.14.0.3
* The SDK documentation now lists the categories that you can use when writing your own blocks. See [Allowed categories](doc/020-NamingAndDoc.md#allowed-categories) for more details.

## 10.11.0.0
* You can now build an extension by skipping uninteresting folders from the build. See [Building a block into an extension](doc/030-BuildingExtensions.md) for more details.
* It is now possible to list the extensions that are uploaded to a Cumulocity instance. See [Building a block into an extension](doc/030-BuildingExtensions.md) for more details.

## 10.7.0.0
* The version 2 API for writing input and output blocks is available.
* The version 1 API for writing input and output blocks is deprecated. Existing blocks will need to be migrated. See [Migrating input and output blocks to the version 2 API](doc/150-MigrateInputOutputBlocks.md) for more details.




