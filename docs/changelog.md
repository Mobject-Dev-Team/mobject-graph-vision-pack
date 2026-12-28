# Changelog

## v0.17.20-beta

- a Display that can't copy an image or container because the router has no memory for it now raises a warning with the reason, e.g. "Not displayed: 35144 KB image: no memory to copy. The graph still has the image". Before, an image was only marked as not sent, and a container just showed empty. `_ITcVnImage` and `_ITcVnContainer` implement mobject-graph's new `I_RefusableCopy`, so this needs mobject-graph v0.20.7
- `F_VN_HoughCircles`: when it refuses an image that needs too much memory, the message now suggests "F_VN_HoughCirclesExp with GRADIENT_ALT". It suggested GRADIENT_ALT alone, which this node can't select. `F_VN_HoughCirclesExp` keeps its message

## v0.17.19-beta

- mobject-core, mobject-graph and mobject-graph-plc-pack are placeholders now, not fixed references. A project gets core v0.10.4, graph v0.20.6 and plc-pack v0.21.7 unless it chooses other versions. Core below v0.11.0, graph below v0.21.0 and plc-pack below v0.22.0 work without rebuilding this library. `TcLibRequires` stops the build with C0032 when a project picks a version outside those ranges. No node changes
- available as a TcPkg package (`Mobject.TwinCAT.Lib.Graph.VisionPack`)
- new constants `TcLibVersion` (MAJOR, MINOR, PATCH, NUMBER, TEXT) holding the library version
- libTest uses the newest installed mobject libraries, through placeholders

## v0.17.18-beta

- references mobject-core v0.10.3 (small collection values no longer need their own allocation, enum types share one name list), mobject-graph v0.20.5 (links are read in place and dependencies built once, so building a graph from a request is about three times faster) and mobject-graph-plc-pack v0.21.6. No node changes. libTest moves with it.

## v0.17.17-beta

- references mobject-core v0.10.2 (expired sessions are checked once a second, and collections no longer allocate change events no one listens to), mobject-graph v0.20.4 (alarm, extension and node checks no longer allocate, so a status poll is much cheaper; GetStatus lists nodes in execution order) and mobject-graph-plc-pack v0.21.5. No node changes. libTest moves with it.

## v0.17.16-beta — HoughCircles(Exp) checks its memory before the call

- fixed: on production (16 Dec), a 3061×3919 image through HoughCirclesExp ran the router (3 GB) out. The call allocates in Tc3_Vision's job tasks (VTask1/VTask2), where no PLC `__TRY` reaches, so they faulted. On 851, PC Bot reproduced it: the PLC task caught its part and stayed in Run, the job tasks were dead, and the next TwinCAT restart took the service down. `F_VN_HoughCircles` and `F_VN_HoughCirclesExp` now estimate the call's working memory in their precheck (`HoughCirclesFitsMemory`, new) and refuse to call when:
  - the estimate is over `VisionPackSettings.MaxHoughCirclesBytes` (new, default 1 GB; 0 for no limit), or
  - the router doesn't have it free now plus `DisplayCopyReserveBytes`: `RouterHasRoomForWork` (new) test-allocates it in 64 MB blocks and frees them.
  The node then fails with INVALIDPARM and "Needs about N MB of router memory, " plus what to change: the lowest `fInvAccuRatio` under the limit (e.g. "use fInvAccuRatio 4.0 or more, or GRADIENT_ALT" at 12 MP), or that the router doesn't have it free now. The PLC keeps running.
- **Behaviour change:** with the 1 GB default, GRADIENT at ratio 1 is refused above about 3.5 MP, although 4 and 6 MP ran on 851 with the router to spare. Graphs at those sizes need `fInvAccuRatio` 2, GRADIENT_ALT, or a larger `MaxHoughCirclesBytes`.
- The router test takes 80–100 ms at 3 MP ratio 1 on the usermode runtime (about 300 ms the first time after activation; 21 ms for GRADIENT_ALT). It stays, because only it sees memory that something else holds.
- The estimate comes from PC Bot's measurements on 851 (Tc3_Vision 5.11.3). With GRADIENT it is 64 × pixels² / fInvAccuRatio² / 1e6 + 25 × pixels bytes; with GRADIENT_ALT, 40 × pixels; then 20% on top. Edges, radii, fParam2 and fMinDist made no difference, and a blank image used as much as a busy one. At ratio 1: 3 MP ≈ 650 MB, 6 MP ≈ 2.3 GB, 12 MP ≈ 9.5 GB. The 1 GB default allows GRADIENT at ratio 1 up to about 3.5 MP.
- Not measured: ratios other than 1, 2 and 4, GRADIENT_ALT at ratio 2 or more, and `F_VN_HoughCircles` beyond 3 MP ratio 1, where it used the same memory as Exp with GRADIENT. Other job-task functions have no such check.
- libTest: `HoughCirclesMemoryGuard_TestSuite` (4 tests, including the hint).
- `F_VN_HoughCirclesExp`'s precheck now also requires `fParam1 > 0`. It is the upper Canny threshold for both methods, and Beckhoff requires it to be > 0.
- `fParam1` and `fParam2` default to 100, which are Beckhoff's defaults (they were 0, and 0 always failed the `fParam2` check). Graphs that set these values explicitly are unchanged.
- Separately, `fParam1` 0 was never a crash route: Beckhoff's function rejects it with INVALIDPARM at no memory cost.
- libTest references 0.17.16.

## v0.17.15-beta

- references mobject-core v0.10.1 (chunked requests are stored under 'req:' + Request-Id, so a large request's follow-up no longer fails with RESPONSE_NOT_FOUND when its Request-Id equals a Response-Id), mobject-graph v0.20.3 and mobject-graph-plc-pack v0.21.4. No node changes.
- libTest references 0.17.15, mobject-core 0.10.1 and mobject-graph 0.20.3.

## v0.17.14-beta — a Display's copy no longer stops the PLC when the router is full

- fixed: on production (16 Dec 10:42 UTC), a Display/ITcVnImage of a 3061×3919 RGB image (36 MB) stopped the PLC. The copy the Display makes each pass, `F_VN_CopyImage` in `_ITcVnImage.TryCopyContentFrom`, ran the router memory out and **threw** "Vision: Memory allocation failed" (0xE8A10102) instead of returning an HRESULT. Display (mobject-graph's `AnyInterfaceDisplayNode`) isn't a `VisionNode`, so the `__TRY` the nodes have since 0.17.4 didn't cover it.
- `_ITcVnImage.TryCopyContentFrom` now, for a source of 4 MB or more:
  - drops its previous copy first, so a copy never needs room for two;
  - test-allocates the copy's size and, at the same time, `VisionPackSettings.DisplayCopyReserveBytes` more (new setting, default 64 MB: what is left for other tasks and the status), and frees both at once (`RouterHasRoomForCopy`, new). With no room it doesn't copy.
  - In every case `F_VN_CopyImage` runs inside `__TRY`.
- A copy that is refused or throws leaves the Display empty, and the status sends `{"imageInfo": <the source's info>, "omitted": "no memory to copy"}` (or `"copy threw 16#…"`). The editor shows "W×H … not sent (no memory to copy)" with no UI change. The next pass with room copies as usual. Smaller images copy exactly as before.
- `_ITcVnContainer.TryCopyContentFrom` gets the same treatment: the elements' size is tested (a container of images holds pointers, so their pixels aren't counted) and `F_VN_CopyContainer` is caught. A refused copy shows null.
- `_ITcVnImage.TryDeserializeFrom` (an image literal on graph load) no longer base64-decodes into a null buffer when `__NEW` fails, and catches `F_VN_CreateImageFromArray`. Either way it returns FALSE instead of stopping the PLC.
- Not covered: the test is a snapshot, so another task can still take the memory between it and the copy (the catch then applies). A graph's own nodes are already caught by `VisionNode`, but a throw there still means the router is full. This doesn't explain what filled it.
- libTest: `TestTryCopyContentFrom_CopiesImage`, `TestTryCopyContentFrom_NoRoomIsOmitted`, `TestTryCopyContentFrom_ThenCopiesAgain`; libTest references 0.17.14.

## v0.17.13-beta — skipped label IDs are a warning, not a failure

- references mobject-graph v0.20.2 (alarm severity) and mobject-graph-plc-pack v0.21.3.
- `LabelIdsSkippedAlarm` (DrawComponents(Exp), "N labels: label IDs not drawn (limit 1000)") is now a warning: it overrides `Severity` to return `E_AlarmSeverity.WARNING`. The status sends `"severity":"warning"`. Before this, the alarm read as a failure:
  - MCP reported the node's outputs as not valid, so an AI client could throw the good image away;
  - in a deployed graph function block, any raised alarm counted as a fault, so the GFB's outputs went back to their defaults.
- `NodeExceptionAlarm` and `PreExecutionCheckFailedAlarm` stay errors, and so does mobject-graph's `FunctionFailedAlarm`.
- `nMaxLabelIds` carries a `description` in its blueprint metadata, so the catalog documents it like its Beckhoff neighbours (the API-doc index only covers Beckhoff's own parameters).
- libTest: `TestSkippedIdsAlarmIsAWarning`; libTest references 0.17.13 and mobject-graph 0.20.2.

## v0.17.12-beta — DrawComponents no longer holds the PLC for minutes drawing label IDs

- `F_VN_DrawComponents` and `F_VN_DrawComponentsExp` gain the parameter `nMaxLabelIds` (default 1000; 0 for no limit). With `bShowLabelID`, the node first reads the highest label with `F_VN_MaxPixelValue` (labels are numbered 1..N). When that's over the limit, the components are drawn in colour without IDs, and the node raises a warning alarm, "N labels: label IDs not drawn (limit 1000)". The node still succeeds.
- Why: drawing an ID costs about 5 ms per label at 2.5 MP and more on larger images, the call ignores the watchdog, and it holds the whole PLC, all ADS for all users, while it runs. On the dev PLC (10 Dec), 2274 labels took 11.5 s, and a 10 MP image held port 851 for 92–116 s.
- Drawing a single component (`nLabelID` >= 0) isn't checked.
- New: `LabelIdsWithinLimit` (Functions/Checks) and `LabelIdsSkippedAlarm`.
- st-codegen 0.1.21 leaves `nMaxLabelIds` out of the generated `F_VN_DrawComponents*` call.
- libTest: `DrawComponentsLabelGuard_TestSuite` (4 tests); libTest references 0.17.12.

## v0.17.11-beta — a large Display no longer stops the PLC

- fixed: on production (9 Dec), a status with large Display images ran the router memory out inside `FB_JsonSaxWriter.AddBase64`. That throws an STL exception ("Memory allocation failed", 0xE8910102) which stops the PLC. `_ITcVnImage.SerializeWith` now sends an image as `{"imageInfo": <the original image's info>, "omitted": "too large"}`, with no `imageData`, when:
  - the status document would go past `VisionPackSettings.MaxStatusImageBytes` (new, default 256 MB of base64), or
  - the router has no room for it now: before a document of 4 MB or more, a single block of 4x the document's size is test-allocated and freed at once (the document can double while it grows, and the RPC response copies it twice). This measures the router inside the pass; `FB_GetRouterStatusInfo` answers cycles later, from before it, or
  - the raw export is over the DINT length `AddBase64` takes, or its buffer can't be allocated (previously not checked).
- The editor shows "Not shown: W×H image is too large for the PLC to send" (ui-vision-pack, Dev Cloud Bot). Images under the limits serialize exactly as before.
- This stops the status step from being the one that throws. It does not reduce what a graph itself allocates: what used the other ~2.7 GB on 9 Dec is still being measured.
- libTest: `TestSerializeWith_OverLimitIsOmitted`; libTest references 0.17.11.

## v0.17.10-beta — ExecuteNeuralNetwork's ipDestImage is no longer empty after a slow model

- fixed: with a model slower than the node's watchdog (`watchdogTimeInUs`, default 0.5 s), `ExecuteNeuralNetwork` returned hresult 16#256 (S_WATCHDOGTIMEOUT, a success code) and an empty `ipDestImage`, although `ipDestImages` held the output. `F_VN_ExecuteNeuralNetwork_MO` ignores the watchdog and runs to the end; the expired watchdog then aborted the `F_VN_GetAt_ITcVnImage` after it. On the dev PLC: Depth Anything V2 small, 4.2 s. The node now disables its watchdog (`WatchdogCheckExtension.Disable`, new), which also applies to the deprecated `ExecuteNeuralNetwork_Async`.
- `ExecuteNeuralNetwork` no longer drops a failed `F_VN_GetAt_ITcVnImage`: its code becomes the node's `hresult`, and the node raises its alarm.
- fixed: any vision node with `watchdogTimeInUs` 0 raised a false alarm, "Watchdog, Msg : OUTOFRANGE, Code : 16#734". `WatchdogCheckExtension.Start` started nothing, but `Stop` still called `F_VN_StopWatchdog`. Now `Stop` only stops a watchdog that `Start` started.
- libTest references 0.17.10.

## v0.17.9-beta — neural networks run as a plain blocking call; the model task is gone

- removed: `NeuralNetworkWorker`, `I_NeuralNetworkWorker`, `NeuralNetworkExecutor`, `I_NeuralNetworkExecutor`, `E_NeuralNetworkJobState` and `VisionPack.UseNeuralNetworkWorker` (Ben, 2026-12-07). A graph is now fully self-contained, with no project task or helper to set up. The worker bought no responsiveness: while any task of the PLC project is mid-cycle, every ADS call to the runtime waits until the cycle ends, so a 4.3 s NnTask cycle held the editor's poll exactly as long as an inline call did. On real-time hardware, TwinCAT's job pools already spread a long Vision call.
- new node `Vision/Neural Network/ExecuteNeuralNetwork` (a VisionNode, synchronous). It calls `F_VN_ExecuteNeuralNetwork_MO` inline and keeps what made the async node useful:
  - `outputNames`, names separated by ';' or ',' (empty: every unconnected output);
  - `ipDestImages`, plus `ipDestImage` for the first output;
  - `executionTimeMs`;
  - `nInputChannels`, checked before the call;
  - the `__TRY`/`__CATCH` guard and the `hrPrev` handling (from VisionNode).
  There's no `timeoutMs`: a blocking call can't be stopped part way.
- `Vision/Neural Network/ExecuteNeuralNetwork_Async` stays registered as deprecated, with the same synchronous implementation, so dev graphs saved with it still load. It's hidden from the add-node menu. Its old `timeoutMs` parameter is ignored on load.
- `F_VN_ExecuteNeuralNetwork`, `_SO` and `_MO` are unchanged.
- libTest: the worker and async suites are removed, and `ExecuteNeuralNetwork_TestSuite` is new. It covers no model (precheck, INVALIDPARM), how `outputNames` is split, a failed `hrPrev`, the exception guard, and the deprecated name. The helper-node precheck tests move to `NeuralNetworkHelperNodes_TestSuite`. libTest references 0.17.9.

## v0.17.8-beta — a failed precheck never reports S_OK

- a node whose precheck fails now sets `hresult` to INVALIDPARM (16#9811070B, what Tc3_Vision returns for an invalid input) instead of leaving it at S_OK. Its precheck alarm stays red and the nodes fed by it are still skipped. The rule is now the same everywhere: a node that didn't succeed never reports S_OK.
- libTest references 0.17.8.

## v0.17.7-beta — a node passing a failure on counts as run

- fixed: in 0.17.6 a node that passed a failed `hrPrev` on returned before `Node.Execute`, so its outcome stayed NOT_RUN. The graph then marked it skipped at the end of the pass and skipped every node fed by it, including a `Display/HRESULT` on its `hresult`, which read 0 (S_OK) after a failure. On the dev PLC, `F_VN_GetAt_ITcVnImage` and `F_VN_ConvertElementTypeExp` chained to a throwing `_MO` both came back skipped. The node now sets its outcome to RAN, so `hresult` (16#80004005 there) reaches whatever is chained to it. Its other outputs stay empty. A disabled node is still skipped as before.
- 0.17.6 is confirmed on the dev PLC: only the `_MO` node goes red, and libTest passes 217/217.
- libTest references 0.17.7.

## v0.17.6-beta — a failure passed through hrPrev raises nothing downstream

- `VisionNode` checks `hrPrev` first. When an earlier node has already failed, it skips the precheck and the call, copies `hrPrev` into `hresult` and raises nothing, which is what Tc3_Vision does with a failed `hrPrev`. Before, a chained node's precheck could still go red about the inputs the failed node never produced: on the dev PLC, `F_VN_GetAt_ITcVnImage` said "ipContainer must be a valid container" after a throwing `F_VN_ExecuteNeuralNetwork_MO`. Now only the node that failed is red, whatever follows it. `PreExecutionCheckExtension.ClearAlarm` clears a precheck alarm left from an earlier run.
- 0.17.5 is confirmed on the dev PLC: after a caught exception, `hresult` reads 16#80004005, and a chained node passes it on quietly.
- libTest references 0.17.6.

## v0.17.5-beta — a caught exception fails the node's hresult

- fixed: after `VisionNode` caught an exception from its call (0.17.4), the node's `hresult` output still held its old value (S_OK), so a node chained through `hrPrev` ran as if nothing had failed. `hresult` is now set to E_FAIL (16#80004005), and the nodes after it pass the failure on quietly, as for any failed call. Only `NodeExceptionAlarm` is raised, not `FunctionFailedAlarm` as well.
- 0.17.4's catch is now confirmed on the dev PLC: a 1-channel image into Depth Anything throws 16#E8A10001 inside OpenCV, and with `nInputChannels` 0 both the async node and the synchronous `_MO` node report it as an alarm. The runtime stays in Run, and the next run works. libTest 217/217 with the divide-by-zero case.
- libTest references 0.17.5.

## v0.17.4-beta — a model can no longer stop the runtime; MatchChannels

- fixed: a neural network input with the wrong channel count (a 1-channel image into Depth Anything) made OpenCV throw a C++ exception inside `F_VN_ExecuteNeuralNetwork_MO`. It didn't return an HRESULT, and the uncaught exception in NnTask stopped the whole PLC runtime (dev PLC, 2026-12-04). Now:
  - `NeuralNetworkWorker` runs the inference inside `__TRY`/`__CATCH`. A caught exception fails that job with "The model threw exception 16#... on this input", and the worker takes the next job.
  - `VisionNode` (every vision node, including the synchronous `F_VN_ExecuteNeuralNetwork`, `_SO` and `_MO`) runs its call inside `__TRY`/`__CATCH` too, and raises the new `NodeExceptionAlarm` with the code.
  - Whether `__CATCH` catches a Tc3_Vision library exception (0xE8A10001) is to be confirmed on the dev PLC.
- new parameter `nInputChannels` (default 0 = no check) on `ExecuteNeuralNetwork_Async`, `F_VN_ExecuteNeuralNetwork`, `_SO` and `_MO`. When set, the node refuses an input with another channel count before it runs: "The model wants 3 channels; ipSrcImage has 1 (use MatchChannels)". For a plain image that's its pixel format's channels; for a 4-D tensor, NCHW's dimension 1 or NHWC's last dimension may match (new function `TensorChannelCount`). 5.11 can't read a model's input shape, so the value comes from the user or the model card.
- new node `Vision/Image Color and Contrast Processing/MatchChannels`: `nChannels` 1 or 3, and `eOrder` (the new enum `E_ChannelOrder`, RGB or BGR) for a 3-channel result.
  - mono becomes 3 channels.
  - colour becomes grey.
  - RGBA drops alpha.
  - colour sources are taken as RGB; an image that already fits is copied, and reordered for BGR.
- `DecodeDetections`: DETR now runs class-aware NMS on its detections when `fOverlapThreshold` < 1 (1.0 turns it off), so its overlapping duplicates are merged. The NMS step is shared with YOLO_V8.
- `DrawDetections`: label text is black or white, whichever reads on the box colour (BT.601 brightness). Before, it was always black, which was hard to read on dark palette colours.
- libTest references 0.17.4 and adds `TestAnExceptionInTheRunFailsTheJobAndTheWorkerCarriesOn` (the fake executor divides by zero) and `TestMatchChannelsWithoutImageFailsItsCheck`.

## v0.17.3-beta — DrawDetections labels at the top edge

- `DrawDetections`: a box touching the top of the image had its label drawn above y=0, mostly clipped. The label now goes inside the box when there's no room above, judged from `fFontScale`.
- libTest references 0.17.3.

## v0.17.2-beta — detection decoding, failed calls raise an alarm

- fixed: a vision node whose own call failed showed no alarm. Its `hresult` output carried the code, but the node looked successful and downstream nodes only said their input image was missing.
  - `VisionNode` now binds a probe to each node's `hresult` output on its first run and raises mobject-graph's `FunctionFailedAlarm` when the result is FAILED, for example "F_VN_ReduceArg, Msg : INVALIDPARM, Code : 16#70B". This applies to every node with an `hresult` output.
  - A failure that arrived through `hrPrev` doesn't raise it again: the node it came from already has. To read `hrPrev`, `VisionNode` uses `InputDataCapture`, a link source that captures the input port's data and declines to bind, so the port isn't changed.
- fixed: `F_VN_ReduceArg`'s `eReduceType` defaulted to 0 (SUM), which `F_VN_ReduceArg` refuses with INVALIDPARM. It's now the `ETcVnReduceType` enum, defaulting to `TCVN_RT_REDUCE_MAX`, and the pre-execution check accepts only MAX or MIN. A graph saved with a number for it should be set again.
- new node `Vision/Neural Network/DecodeDetections`: turns a detector's raw output into detections.
  - outputs:
    - `ipRectangles`: `ContainerType_Vector_TcVnRectangle_DINT`, in source-image pixels.
    - `ipScores`: `Vector_REAL`.
    - `ipClassIds`: `Vector_DINT`.
    - `nCount` and `hresult`.
  - `eFormat` (new enum `E_DetectionFormat`, registered as a datatype):
    - `YOLO_V8`: `[1,4+nc,N]` (or transposed) for YOLOv8/YOLO11. Best class per anchor, a score threshold, then class-aware NMS (`F_VN_NonMaxSuppressionExp`).
    - `YOLO_END2END`: `[1,N,6]` for YOLOv10/YOLO26. A threshold only.
    - `DETR`: logits `[1,N,nc+1]` plus `ipBoxes` `[1,N,4]`, normalised. Per-query softmax, then the best real class.
  - other parameters:
    - `fScoreThreshold` (0.25) and `fOverlapThreshold` (0.45).
    - `nInputWidth`/`nInputHeight` (640): the model's input size.
    - `nSourceWidth`/`nSourceHeight` (0 = stay in input pixels) with `bLetterbox` (TRUE undoes a centred letterbox, FALSE a stretch). Boxes are clipped to the source image.
  - a tensor in the wrong layout gives INCOMPATIBLE (16#9811070E).
  - a box clipped away to nothing (wholly outside the source image) is dropped.
- new node `Vision/Neural Network/DrawDetections`: draws a whole container of detections on a copy of `ipSrcImage`, so no loop is needed.
  - inputs: `ipRectangles`, plus optional `ipScores` and `ipClassIds`.
  - parameters:
    - `aColor` (green), `nThickness` (2) and `fFontScale` (0.5).
    - `bShowLabels`: labels each box "name 0.87" (or "#2 0.87") with `F_VN_PutLabelExp`.
    - `sLabels`: class names separated by commas or newlines, up to 255 characters.
    - `bColorByClass`: a fixed 7-colour palette instead of `aColor`.
- `ExecuteNeuralNetwork_Async`: `outputNames` now takes `,` as well as `;` between names, and drops spaces around each name. `"logits,pred_boxes"` used to be looked up as one name and failed with INVALIDPARM.
- libTest references 0.17.2 and adds `TestDecodeDetectionsWithoutOutputFailsItsCheck` and `TestDrawDetectionsWithoutImageFailsItsCheck`.

## v0.17.1-beta — no watchdog on the async inference

- removed `maxExecutionMs` from `ExecuteNeuralNetwork_Async`, `MaxExecutionMs` from `NeuralNetworkWorker.TrySubmit`, and the worker's `LastFunctionsMonitored`. On the dev PLC (YOLOS-tiny), `F_VN_ExecuteNeuralNetwork_MO` ignored the Vision watchdog: a 500 ms limit let a 1234 ms run finish, so the parameter promised a bound it could not keep. `timeoutMs` is the bound. On a timeout the node gives up and the inference runs to the end in the model task, which then drops its result.
- measured on the dev PLC with 0.17.0:
  - YOLOS-tiny runs in 1146–1311 ms in NnTask.
  - SqueezeImage turns the logits into [100,92], and F_VN_SoftMax then succeeds.
  - one model run at the same time in the graph task and in NnTask gives identical results.
  - router memory is steady across runs.
- new node `Vision/Neural Network/SoftMaxRows`: a softmax along each row of a 2-D REAL image, so every row sums to 1. Detectors need it: `F_VN_SoftMax` normalises the whole image, so YOLOS's [100,92] logits came out as one distribution over all 9200 values instead of 100 sets of class scores. Each row's maximum is subtracted before `EXP`. A 3-D input fails its check with a pointer to SqueezeImage.
- references mobject-graph-plc-pack v0.21.2 (TwinCAT Status as an async node, for the editor's 1-pass Run).
- libTest references 0.17.1 and adds `TestSoftMaxRowsWithoutImageFailsItsCheck`.

## v0.17.0-beta — run neural network inference in a model task

- new node `Vision/Neural Network/ExecuteNeuralNetwork_Async` (an mobject-graph `AsyncNode`): the inference runs in the project's own slower task while the graph waits, so the graph task, which also serves the editor's ADS RPC, keeps its cycle. A YOLOS-tiny run takes 1.6–2.4 s on the dev PLC, so run inline it stalled RPC.
  - inputs `ipNeuralNetwork`, `ipSrcImage`, `hrPrev`.
  - parameters:
    - `outputNames`: `;`-separated, exactly as `F_VN_GetNeuralNetworkLayerNames` gives them; empty returns every unconnected output.
    - `maxExecutionMs` (default 5000): the Vision watchdog around the inference.
    - `timeoutMs` (default 10000): inherited; covers waiting for another node's inference as well.
  - outputs:
    - `ipDestImages` (in `outputNames` order).
    - `ipDestImage`: the first output.
    - `executionTimeMs`: the inference alone, from the CPU counter.
    - `hresult` and `error`.
  - the input image is copied when the node starts, so later runs of the graph never change what the model sees.
  - failures name their cause:
    - `This PLC has no model task: call a NeuralNetworkWorker from a slower task (see docs)`. There is no inline fallback.
    - `No model loaded`.
    - `The model task is not running: ...`, when a queued job goes unpicked for 5 s.
    - a watchdog stop.
    - low router memory.
    - `Inference failed, error 16#...`.
- new `NeuralNetworkWorker` FB (folder `Workers/NeuralNetwork`). A library can't create a task, so the project:
  - adds a task below the graph task (Vision Studio: `NnTask`, priority 20, 10 ms, no watchdog);
  - calls `worker.CyclicCall()` from it;
  - hands the worker to the pack before installing it, with `visionPack.UseNeuralNetworkWorker(NN_TASK.worker)`.
- how the worker shares jobs with the graph task:
  - one job at a time: a second node waits (BUSY).
  - the two tasks share one slot guarded by a `TestAndSet` lock. The lock is held only for a few field copies, never during the inference, so neither task ever waits on the other.
  - references: the worker takes its own on the model and image, and hands the output container's to the node. An abandoned job's results (a timeout, or the graph stopped) are released when they arrive.
- memory and diagnostics:
  - before each job the worker checks free router memory against `MinFreeMemoryMB` (default 400) and refuses the job rather than failing mid-run.
  - `LastFunctionsMonitored` says whether the inference honoured the Vision watchdog.
- new node `Vision/Neural Network/SqueezeImage`, which drops size-1 dimensions:
  - `nAxis` -1 (the default) drops leading ones while more than 2 dimensions remain, e.g. YOLOS logits [1,100,92] become [100,92], which 2-D functions such as `F_VN_SoftMax` can read.
  - `nAxis` >= 0 drops that one dimension.
  - outputs `aShape`.
  - `F_VN_ReshapeImage` stays for general reshapes.
- libTest references 0.17.0 and adds `NeuralNetworkWorker_TestSuite` (the job slot with a fake executor: run, BUSY, abandon before, during and after a run, failure, tickets, refcounts) and `NeuralNetworkAsyncNodes_TestSuite`.

## v0.16.3-beta — mobject-graph 0.20.1

- references mobject-graph v0.20.1 (node and graph cycle times from the CPU counter; on UmRT DC time stands still within a cycle, so every `lastCycleTimeInNs` was 0) and mobject-graph-plc-pack v0.21.1, which moves to the same mobject-graph. No node changes. libTest moves with it.

## v0.16.2-beta — show a loaded neural network on a Display node

- fixed: a Display/ITcVnNeuralNetwork node always sent `null`, even with a model loaded, so 0.16.1's description never reached the editor. The Display node serializes its own copy, made with `TryCopyContentFrom`, and `_ITcVnNeuralNetwork.TryCopyContentFrom` did nothing. It now shares the model instead of copying it: it takes a `TcAddRef` and releases the model it held before. An unchanged model returns early, since Display copies every cycle.
- libTest references 0.16.2 and adds `TestTryCopyContentFrom_Empty` and `TestTryCopyContentFrom_WrongType`.

## v0.16.1-beta — describe a loaded neural network

- `_ITcVnNeuralNetwork.SerializeWith` now describes the model so a Display node can show it, instead of always sending `null`:
  - no model: `null`, as before.
  - loaded: `{"loaded":true,"type":"<GetTypeName>","inputs":[{"name":"..."}],"outputs":[{"name":"..."}]}`, plus `"truncated":true` when a name list is longer than 255 characters.
  - names come from `F_VN_GetNeuralNetworkLayerNamesExp_String` (inputs, then unconnected outputs). Tc3_Vision 5.11 has no API for layer shapes or element types, so there are none.
  - the description is worked out once per model and cached, because Display serializes every cycle. If a call fails (no licence, for instance), that list is empty and the model still shows as loaded.
- libTest references 0.16.1 and adds `TestSerializeWith_Empty` to `_ITcVnNeuralNetwork_TestSuite`. Describing a real model needs an ONNX file and the licence, so that isn't covered here.

## v0.16.0-beta — neural network nodes

- new datatype `ITcVnNeuralNetwork` (`_ITcVnNeuralNetwork`), so a loaded model can travel along a link. Nothing in this library produces one: the loader, `LoadNeuralNetwork_FromResource`, lives in cloud-vision-toolkit's Main and outputs this type. Like the other interface types, it isn't serialized.
- added the neural network nodes under `Vision/Neural Network/`:
  - `F_VN_ExecuteNeuralNetwork`: runs a model on a preprocessed input tensor and returns one output layer.
  - `F_VN_ExecuteNeuralNetwork_SO`: the same, with `sOutputName` choosing the output layer (empty means one output layer).
  - `F_VN_ExecuteNeuralNetwork_MO`: outputs several layers as a container of images. `ipOutputNames` is optional; left unwired, every unconnected output layer is returned.
  - `F_VN_GetNeuralNetworkLayerNames`: lists a model's layer names. `bOnlyOutputs` defaults to TRUE.
  - `F_VN_GetNeuralNetworkLayerNamesExp`: the same, with `eLayerNameType` choosing all, outputs (the default) or inputs.
  - the deprecated `_SingleLayerOutput` / `_MultiLayerOutput` variants are not registered.
- with no model connected, each of these nodes fails its pre-execution check with `No model loaded`. Tc3_Vision would return INVALIDPARM (0x9811070B), the same code it gives for a missing image.
- libTest references vision pack 0.16.0 and adds `NeuralNetworkNodes_TestSuite` (the no-model check on all five nodes) and `_ITcVnNeuralNetwork_TestSuite`. Running a real model needs an ONNX file and the TF7810 licence, so that isn't covered here.

## v0.15.0-beta — TwinCAT Vision 5.11

- resolves Tc3_Vision 5.11.3.0 (was 5.10.3.0) in the library and libTest. A PLC which links this version needs the TC3 Vision 5.11 runtime.
- added the 5.11 nodes:
  - `Vision/Image Filtering/F_VN_Thinning` and `F_VN_ThinningExp`: thin a binary USINT image to a one pixel wide skeleton (Zhang-Suen). Exp exposes `nMaxIterations` and `nBorderExtension`.
  - `Vision/Image Analysis/F_VN_ExtractSkeletonChains` and `F_VN_ExtractSkeletonChainsExp`: the skeleton as ordered point chains (`Vector_Vector_TcVnPoint2_DINT`) with per-point thickness (`Vector_Vector_REAL`). Exp adds chain lengths, closed flags and component indices, and the output mode, thickness bound, noise filter, spur pruning, border extension and distance type.
  - `Vision/Geometric and Coordinate Transformations/Calibration/F_VN_CreateUndistortionMaps` and `F_VN_CreateUndistortionMapsExp` (Metrology 2D): remap maps which compensate lens distortion. Exp adds the new camera matrix and the map 1 type (INT with 2 channels, or REAL with 1 or 2).
- added the 5.11 enums `ETcVnSkeletonOutputMode`, `ETcVnThinningBorderExtension` and `ETcVnStringEncoding`.
- `ETcVnPixelPackMode` now offers `TCVN_PPM_MONO14P` (Mono14p or BayerXX14p, value 13). It had been left out on the belief that the library did not define it; the installed 5.11.3.0 library (and 5.10.3.0) does. This clears the last gap in the API audit.
- libTest references vision pack 0.15.0 and adds suites for the three enums and `Vision511Nodes_TestSuite` (thinning a bar, the main line of a bar, a ring kept closed, identity undistortion maps in REAL and fixed point).

## v0.14.0-beta — mobject-graph 0.20.0

- rebuilt against mobject-graph 0.20.0 (async nodes) and mobject-graph-plc-pack 0.21.0. No node changes.
- libTest references vision pack 0.14.0 and mobject-graph 0.20.0.

## v0.13.2-beta — flat matrix values

- TcVnMatrix3x3_LREAL and TcVnMatrix2x3_LREAL (and their `ARRAY [0..2, 0..2]` / `ARRAY [0..1, 0..2] OF LREAL` bases) now accept a flat row-major list such as `[1,2,3,4,5,6,7,8,9]` as well as nested rows `[[1,2,3],[4,5,6],[7,8,9]]`. A flat value used to be skipped without an error, so the matrix silently stayed all zeros. The first element decides the form; a value that mixes flat and nested elements now fails to deserialize.
- libTest references the current library and adds `_TcVnMatrix3x3_LREAL_TestSuite` (nested, flat, flat 2x3, mixed and bad-element cases).

## v0.13.1-beta — array deserialize result

- All 29 array datatypes (points, vectors, matrices, `TcVnArray*`, `ARRAY [..] OF ...`) reported every deserialization as failed: `TryDeserializeArrayValues` never returned TRUE. The elements were still read, so Literal values arrived (verified on hardware on v0.13.0), but the result was wrong. It now returns TRUE when every element was read and stops at the first element that fails.
- Depends on mobject-graph-plc-pack v0.20.1 (the same fix).

## v0.13.0-beta — graph function blocks

- Moved to mobject-graph v0.19.0 (graph function blocks) and mobject-graph-plc-pack v0.20.0. No node changes.

## v0.12.1-beta — watershed size check

- WatershedSegmentationExp now fails its pre-check when ipMarkers is not the same size as ipSrcImage. Without the check the call reached OpenCV's `src.size() == dst.size()` assertion, which raised a PLC exception and stopped PlcTask on production (9 Nov 2026).
- CreateStructuringElement had an empty pre-check; it now requires nWidth and nHeight to be greater than 0.

## v0.12.0-beta — Vision 5.10.2 source work

- Added 23 TC3 Vision Base nodes that need no new datatypes: NonMaxSuppression/Exp, ReshapeImage, ConvertDataLayout, ApplyLut, BlendImages, FuseImagesArray, ReinterpretUnsupportedImage, CopyIntoDisplayableImageExp, TransformIntoDisplayableImageExp2, InnerCircle/Exp, FourierDescriptors, HoughLinesExp, GetAffineTransformation2DExp, ConvertContainerType, SortContainer/Exp, EraseFromContainer and MultiplyWithContainerElements1-4. Sort, Erase and Multiply work on a copy (ipSortedContainer / ipDestContainer), so the upstream container is only read. FuseImagesArray takes up to ten images as separate inputs.
- SortDetectedPatternPoints now takes ipPatternPoints as an input (TcVnPoint3_REAL) and returns a sorted copy as ipSortedPoints. It previously registered the reference pattern only as an output and could never run. ipPatternPoints is still offered as an output so saved graphs load.
- HomographyExp's fConfidence check always failed, so the node could never run; FilterGoodMatches' fMaxKnnRatio check tested fMaxDist and never fired. Both are fixed.
- Built and runtime-checked on TwinCAT 3.1.4026.28 (dev UmRT): all 23 nodes register and the library loads under GraphPlc. Production's earlier 0.11.0 build (`d3dc717`) already contained the items below up to the SolvePnP change; this release supersedes it.

- Added 15 value datatype wrappers and 41 enabled enum values from the Vision 5.10.2 reference. MONO14P remains disabled for the selected 5.10.3.0 build.
- Added SalientFeatures, FindRois, and MergeRegions graph nodes.
- Added eight image/matching nodes: InvertImageColorExp, NormalizeImageExp, MatchTemplateExp, MatchTemplateAndEvaluateExp, MatchDescriptorsBFExp, MatchDescriptorsKnnBFExp, MatchContours, and MatchContoursExp. Expert inputs include optional masks; template evaluation also exposes match scores.
- Added image/matching precondition checks. Regression tests are deferred to a separate branch; the initial fixtures were removed in `604c579`.
- Added ten polarization and coordinate image nodes: demosaicing, angle/degree of linear polarization, glare reduction, and Cartesian/polar angle, magnitude, and coordinate image conversions (including expert variants).
- Added eight geometric transformation nodes: ConvertMaps, RemapImage/Exp, RemapImageToLogPolarSpaceExp/Exp2, RemapImageToPolarSpaceExp/Exp2, and AlignRotatedImageRegionExp, with shared validation for supported map pairs.
- Added the enclosing-triangle area output and preserved its value when execution fails or is skipped.
- Corrected the Huber enum and BRISK member labels while keeping legacy serialized values readable.
- Preserved the Vision 5.10.3.0 resolutions, GVCP constructor fixes, and corrected merge-region option from `604c579`.
- Added twelve measurement nodes completing the expert edge metrology family: LocateAxisAlignedEdges/Exp, LocateCircularArcExp/Exp2, LocateEdgeExp2, LocateEdgesExp2, LocateEllipseExp2, MeasureAngleBetweenEdgesExp/Exp2, MeasureEdgeDistanceExp2, and MeasureMinEdgeDistanceExp/Exp2. Optional edge-point, edge-strength, contour, distance, and derivative outputs may be left unconnected.
- Added the eight reference-keypoint matching nodes, closing the TC3 Vision Matching backlog: FindReferenceKeyPointsInImage/Exp plus the AKAZE, BRISK, and ORB variants and their expert forms. Together with the MatchDescriptors nodes these locate a known reference image in a source image and return its perspective transformation.
- **breaking** the elementwise container statistics nodes (Max/Min/Median, 96 typed variants) and LocateEllipseExp no longer register their result as an input port. The result was offered as both an input and an output, and because an input port aliases the upstream node's storage, connecting it made the call write its result into whichever node fed the edge. The result remains available as an output. A saved graph breaks only if it actually connected one of these input ports; none of the shipped examples do, but such a graph fails to deserialize as a whole rather than dropping the one link.
- ClipLineToBoundary (all three variants) now exposes aStartPoint and aEndPoint as outputs. They are documented as returning the clipped points but were registered as inputs only, so the node's results were unreachable from its outputs. The inputs are kept so existing saved links still resolve.
- SetImageChannel and WhiteBalance keep their ipDestImage input. Writing into a supplied destination is how the Golden Template and Colour Balance examples compose an image one channel at a time, sequenced with hrPrev, so it is a supported idiom rather than an oversight.
- Added the five code reading nodes, closing the TC3 Vision Code Reading backlog: AnalyzeBarcodeWalsh and DetectBarcodesWalsh, which pair to tune and then run Walsh barcode detection, plus ReadBarcodeRoi/Exp and ReadDataMatrixCodeRoiExp. The ROI readers accept only the barcode types their documentation lists as supported.
- The audit tool now reports write-through input ports (`port-write-through.csv`, counted in `summary.json`), so ports whose result the native call writes back through an input edge are a tracked category rather than something to rediscover.
- Added fifteen calibration and coordinate transformation nodes, so a calibration result can now be used: TransformCoordinatesImageToWorld, TransformCoordinatesWorldToImage and TransformCoordinatesPlanar (point and container forms each), ImagePointsWorldDistance, CalibrateCameraManually/Exp, CalibrateCameraPlanarExp, DetectPatternPoints2, DetectPatternPointsExp, SortAxisAlignedPatternPoints, and DecomposeHomography/Exp. SortAxisAlignedPatternPoints sorts a copy and returns it as ipSortedPoints, leaving the input container unchanged.
- The audit tool now reports in-place input ports (`port-in-place.csv`, counted in `summary.json`, plus an `in_place_params` column in `functions.csv`): inputs whose upstream object the native call modifies, such as sorting, appending to or drawing into it. These change the upstream node's data for every other consumer of that output. 281 registered nodes are listed for review: container editing, drawing, pixel and ROI setters, region copy and the Hough transforms.
- The audit tool now exports `var-output-ports.csv`: every node output bound to a genuine VAR_OUTPUT parameter (48 ports on 33 nodes), keyed by graph path. ST binds these with `=>`, and blueprints can't say which parameters they are, so the ST codegen pack checks its hand-maintained override table against this file.
- SolvePnP and SolvePnPExp now take aCameraMatrix and aDistortionCoefficients as inputs. They were registered only as outputs, so a calibration result couldn't be connected and the solve always ran on an all-zero camera matrix. Both are still echoed as outputs, so saved graphs still load. The reference point count check now reads ipReferencePoints (it compared ipImagePoints with itself), a camera matrix without positive focal lengths is rejected, and SolvePnPExp requires exactly 4 points for P3P, AP3P and IPPE_SQUARE.
- The audit tool now reports input-as-output ports (`port-input-as-output.csv`, counted in `summary.json`): InOut parameters the call only reads that a node registers only as an output. It also recognises more result wordings ("Resulting ...", "Output parameter ...", "... filled by this function", plus a table for results only identifiable by name), which both port checks share.
- Comprehensive runtime tests remain pending.

## v0.11.0-beta

- Added nodes
- added support for mobject-graph v0.18.0
- updated to support mobject-core v0.10.0

## v0.10.0-beta

- updated to 4026.22
- added support for mobject-core v0.9.0
- added support for mobject-graph v0.17.0
- added support for mobject-graph-plc-pack v0.18.0
- 4026 unable to copy .value to .value when reference, changed to trycopyto.
- bug fix IsRoiSizeOk
- fixed container stats
- added enums

## v0.9.0-alpha

- added support for mobject-graph v0.16.0
- added support for mobject-graph-plc-pack v0.17.0
- added support for mobject-core v0.7.0

## v0.8.0-alpha

- added support for mobject-graph v0.15.0
- added support for mobject-graph-plc-pack v0.16.0
- added support for mobject-core v0.6.0
- updated support for new TryCopyContent

## v0.7.0-alpha

- added support for mobject-core v0.5.0
- added support for mobject-graph v0.14.0
- added support for mobject-graph-plc-pack v0.15.0

## v0.6.0-alpha

- added support for mobject-core v0.4.0
- added support for mobject-graph v0.12.0
- added support for mobject-graph-plc-pack v0.14.0

## v0.5.0-alpha

- added support for mobject-graph v0.11.0
- added support for mobject-graph-plc-pack v0.12.0

## v0.4.0-alpha

- added support for mobject-graph v0.10.0
- added support for mobject-graph-plc-pack v0.11.0
- added Node_F_VN_GaussianFilter

## v0.3.0-alpha

- added support for mobject-graph v0.9.0
- new style of installation using I_GraphPack
- updated to support mobject-core v0.3.0

## v0.2.0-alpha

- name change to mobject-graph-vision-pack

## v0.1.0-alpha

- Initial code
