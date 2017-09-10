## Library Usage examples

[![GoDoc](https://img.shields.io/badge/api-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/Guitarbum722/align) 

#### Create an `Align`

NewAlign creates and initializes a ScanWriter with in and out as its initial Reader and Writer
and sets del to the desired delimiter to be used for alignment.
It is meant to read the contents of its io.Reader to determine the length of each field
and output the results in an aligned format.
Left Justification is used by default.  See UpdatePadding to set the Justification.

```go
input := strings.NewReader("first,middle,last")
output := bytes.NewBufferString("")

aligner := align.NewAlign(input, output, ",", "\"") // io.Reader, io.Writer, input delimiter, text qualifier
```

#### Update the Padding Options if applicable

Use the `PaddingOpts` type to configure padding related output.

```go
aligner.UpdatePadding(
    align.PaddingOpts{
            Justification:  align.JustifyCenter,
            ColumnOverride: map[int]Justification{
                2: align.JustifyRight,
                3: align.JustifyLeft,
            },
            Pad:            3, // default is 1
    }
)
```

#### Filter the output columns

```go
aligner.FilterColumns([]int{3,4,7,10}]) // indexed starting with 1
```

#### Output delimiter / Separator

```go
aligner.OutputSep("|")
```

#### Align the text

```go
aligner.Align()
```