## Summary

Class representing the main visualizer class

## Methods

### fromDocumentReader <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Factory for creating a visualizer by a ZugferdDocumentReader_

#### Signature

```php
public static function fromDocumentReader(
  horstoeko\zugferd\ZugferdDocumentReader $documentReader,
  ?horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract $renderer = null,
): \ZugferdVisualizer
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentReader | horstoeko\zugferd\ZugferdDocumentReader | :x: |
| renderer | horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdVisualizer__

### fromDocumentBuilder <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Factory for creating a visualizer by a ZugferdDocumentReader_

#### Signature

```php
public static function fromDocumentBuilder(
  horstoeko\zugferd\ZugferdDocumentBuilder $documentBuilder,
  ?horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract $renderer = null,
): \ZugferdVisualizer
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentBuilder | horstoeko\zugferd\ZugferdDocumentBuilder | :x: |
| renderer | horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract | :heavy_check_mark: |

#### Returns

Returns a value of type __\ZugferdVisualizer__

### __construct

> [!CAUTION]
> Deprecated v2.0.0 Direct call of constructor will be removed in the future. Use static factory methods instead

#### Summary

_Constructor_

#### Signature

```php
public function __construct(
  horstoeko\zugferd\ZugferdDocumentReader $documentReader,
  ?horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract $renderer = null,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| documentReader | horstoeko\zugferd\ZugferdDocumentReader | :x: |
| renderer | horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract | :heavy_check_mark: |

### setRenderer

#### Summary

_Setup the renderer to use for generating markup_

#### Signature

```php
public function setRenderer(
  horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract $renderer,
): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| renderer | horstoeko\zugferdvisualizer\contracts\ZugferdVisualizerMarkupRendererContract | :x: |

### setTemplate

#### Summary

_Set the template to use in the specified renderer_

#### Signature

```php
public function setTemplate(string $template): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| template | string | :x: |

### setDefaultTemplate

#### Summary

_Sets the built-in template (and switch the markup-rendering engine to the default renderer)_

#### Signature

```php
public function setDefaultTemplate(): void
{
}

```

### addPdfFontDirectory

#### Summary

_Add an additional directory where the PDF-Engine will<br/>search for fonts_

#### Signature

```php
public function addPdfFontDirectory(string $directory): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| directory | string | :x: |

### addPdfFontData

#### Summary

_Add a font definition_

_- Example 1: ``$visualizer->addPdfFont('frutiger', 'R', 'Frutiger-Normal.ttf')``<br/>- Example 2: ``$visualizer->addPdfFont('frutiger', 'I', 'FrutigerObl-Normal.ttf')``_

#### Signature

```php
public function addPdfFontData(string $name, string $style, string $filename): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| name | string | :x: |
| style | string | :x: |
| filename | string | :x: |

### setPdfFontDefault

#### Summary

_Sets the default PDF default font_

#### Signature

```php
public function setPdfFontDefault(string $pdfFontDefault): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFontDefault | string | :x: |

### setPdfPaperSize

#### Summary

_Sets the PDF papersize_

#### Signature

```php
public function setPdfPaperSize(string $pdfPaperSize): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfPaperSize | string | :x: |

### setPdfPreInitCallback

#### Summary

_Set the callback which is called before the internal instance<br/>of the PDF-Engine is instanciated_

#### Signature

```php
public function setPdfPreInitCallback(callable $callback): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callback | callable | :x: |

### setPdfRuntimeInitCallback

#### Summary

_Set the callback which is called after the internal instance<br/>of the PDF-Engine is instanciated_

#### Signature

```php
public function setPdfRuntimeInitCallback(callable $callback): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| callback | callable | :x: |

### renderMarkup

#### Summary

_Renders the markup (HTML)_

#### Signature

```php
public function renderMarkup(): string
{
}

```

#### Returns

Returns a value of type __string__

### renderPdf

#### Summary

_Renders the PDF by markup (HTML) and returns the PDF as a string_

#### Signature

```php
public function renderPdf(): string
{
}

```

#### Returns

Returns a value of type __string__

### renderPdfFile

#### Summary

_Renders the PDF by markup (HTML) to a physical file_

#### Signature

```php
public function renderPdfFile(string $toFilename): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |
