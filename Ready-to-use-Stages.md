| picture | stage name | input/output signature | consume/produce signature* | fully qualified class name | description |
| --- | --- | --- | --- | --- | --- |
| TODO   | Distributor | 1:n | 1:1 | teetime.stage.basic.distributor.Distributor | TODO |
| TODO   | Merger | n:1 | 1:1 | teetime.stage.basic.merger.Merger | TODO |
| | | | | |
| TODO   | InitialElementProducer | 0:1 | 0:1 | teetime.stage.InitialElementProducer | TODO |
| TODO   | InitialElementProducer | 0:1 | 0:1 | teetime.stage.ObjectProducer | TODO |
| TODO   | CollectorSink | 1:0 | 1:0 | teetime.stage.CollectorSink | TODO |
| | | | | |
| TODO   | Clock | 0:1 | 0:1 | teetime.stage.Clock | TODO |
| TODO   | CollectorSink | 1:0 | 1:0 | teetime.stage.CollectorSink | TODO |
| TODO   | Counter | 1:1 | 1:1 | teetime.stage.Counter | TODO |
| | | | | |
| TODO   | Directory2FilesFilter | 1:1 | 1:n | teetime.stage.io.Directory2FilesFilter | TODO |
| TODO   | FileExtensionSwitch | 1:n | 1:1 | teetime.stage.FileExtensionSwitch | TODO |

---
__*__ per single execution of the stage