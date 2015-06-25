| picture | stage name | input/output signature | consume/produce signature* | fully qualified class name | description |
| --- | --- | --- | --- | --- | --- |
| TODO   | Distributor | 1:n | 1:1 | teetime.stage.basic.distributor.Distributor | TODO |
| TODO   | Merger | n:1 | 1:1 | teetime.stage.basic.merger.Merger | TODO |
| | | | | |
| TODO   | InitialElementProducer | 0:1<T> | 0:1 | teetime.stage.InitialElementProducer<T> | TODO |
| TODO   | InitialElementProducer | 0:1<T> | 0:1 | teetime.stage.ObjectProducer<T> | TODO |
| TODO   | CollectorSink | 1<T>:0 | 1:0 | teetime.stage.CollectorSink<T> | TODO |
| | | | | |
| TODO   | Clock | 0:1<Long> | 0:1 | teetime.stage.Clock | TODO |
| TODO   | CollectorSink | 1<T>:0 | 1:0 | teetime.stage.CollectorSink<T> | TODO |
| TODO   | Counter | 1<T>:1<T> | 1:1 | teetime.stage.Counter<T> | TODO |
| | | | | |
| TODO   | Directory2FilesFilter | 1<File>:1<File> | 1:n | teetime.stage.io.Directory2FilesFilter | TODO |
| TODO   | FileExtensionSwitch | 1<File>:n<File> | 1:1 | teetime.stage.FileExtensionSwitch | TODO |

---
__u*__ per single execution of the stage