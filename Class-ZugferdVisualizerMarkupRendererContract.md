## Summary

Interface representing the markup renderer contract

## Methods

### templateExists <span style="color: white; background-color: red; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[abstract]``</span>

#### Summary

_Returns true if the given template exists, otherwise false_

#### Signature

```php
abstract public function templateExists(string $template): bool;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| template | string | :x: |

#### Returns

Returns a value of type __bool__

### render <span style="color: white; background-color: red; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[abstract]``</span>

#### Summary

_Render the HTML markup for the Zugferd document_

#### Signature

```php
abstract public function render(horstoeko\zugferd\ZugferdDocumentReader $document, string $template): string;

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| document | horstoeko\zugferd\ZugferdDocumentReader | :x: |
| template | string | :x: |

#### Returns

Returns a value of type __string__
