# ZPL examples for Zebra printers

Each file defines one label. Open a preview to edit the commands or download the .zpl file. Start with 203 dpi (8 dots/mm) unless the filename says 300 dpi (12 dots/mm). Check your printer settings and test on spare stock before production.

| Example | What to check | Preview |
|---|---|---|
| [bin-203.zpl](bin-203.zpl) | Same 50 × 30 mm bin label at 203 dpi. Compare the physical size and module width. | [Edit label](https://labelinspector.org/zpl-viewer/#zpl=LcoxCoAwDAXQPafwABFi2qFrqgSEEgUHW4d__2O49M0P3Qj3m0UIrWkWgl9JWTNMgpNyUvhRz1hs3RT-zFAEdSjqHlyEBwcH_LBZ-kc_) |
| [bin-300.zpl](bin-300.zpl) | Same 50 × 30 mm bin label at 300 dpi. Compare the physical size and module width. | [Edit label](https://labelinspector.org/zpl-viewer/#dpmm=12&zpl=i4tw5IoLCDczMOCK8_ExNjPginPzN7HQMTaLczTw0zGx0DGxiHNzcfL0U3DUNTSKcwuGKjA0MohzijSOc3L2A7F1InX8dPzi3FwcoYoiorgA) |
| [qr.zpl](qr.zpl) | Scan the QR code to read the equipment ID. | [Edit label](https://labelinspector.org/zpl-viewer/#zpl=TcoxCoAwDAXQPWeJEH6DulZqplItDhaHf_9jiJtvfhxZeN5uJqwVbsI4EhTOrTeFzozSs-59ssXBuL4AM12d2ZomaAKj_MN45AU) |
| [wrap.zpl](wrap.zpl) | A forced line break separates the item and storage instruction. | [Edit label](https://labelinspector.org/zpl-viewer/#zpl=i4tw5IoLCDcxMOCK8_ExMjHginPzNzLRMbaIczTw0zE20DE2iHNzMjY10jHRMdPxiXNzCUgsKilWyM4sUTAyiVELLskvSlXIzFNIVEgpqlQoyElMTo1zC-aKi4jiAgA) |
| [datamatrix.zpl](datamatrix.zpl) | Plain Data Matrix with a serial number. This example uses no GS1 fields. | [Edit label](https://labelinspector.org/zpl-viewer/#zpl=XcoxCoAwEATA_t5ywrI5NG1EUoUopDBY7P-fIbbWM5rFdN0BmFpjwFTPtHpk7bN7dgKqx-gLuIXq-JygZ6ige6In_sJ87AU) |
| [rotate.zpl](rotate.zpl) | Compare normal and clockwise text using the same font. | [Edit label](https://labelinspector.org/zpl-viewer/#zpl=i4tw5IoLCDcxMOCK8_ExMjHginPzN7LQMTaIczTw0zE20zE2i3NzCXJ09lZwinMLBktbGkDkg7DJR0RxAQA) |

## Why the two bin labels match

A 50 mm label spans 400 dots at 8 dots/mm and 600 dots at 12 dots/mm. A 0.25 mm Code 128 module needs two or three dots respectively. Compare the ^PW and ^BY commands in the files.

These examples are maintained by the creator of [Label Inspector](https://labelinspector.org/). Previews use its browser-based ZPL viewer.
