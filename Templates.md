# Project structure
Document templates are defined in docgenerator/app/src/app/paper/paper.component.html

# Switch between templates
In order to render template ```*appRandomTemplate``` directive is used. This directive is used instead of standard ```[ngTemplateOutlet]```.

## *appRandomTemplate usage:

*Given 'classic' and 'akte_01' are templates, defined in paper.component.html, the directive can be used to render:*

1) A single template with randomized CSS properties:

``` <div *appRandomTemplate="[akte_01]"></div> ```

2) A randomly selected template form list:

```<div *appRandomTemplate="[akte_01, classic]"></div>```

# Create a new template

## Definition

Template is defined within <ng-template  #template-name></ng-template> tag. 

## Naming convention

The template should be named after the original document. For example original document name - *Akte_01_-_001_page1.jpeg*, template name - *akte_01*

## Randomization

### Randomize CSS properties

Any tag may be supplied with one of the **attributes** that randomize CSS properties within certain interval or list of values.

#### Syntax

random-{type_of_values}-{css_property}="{values_as_string}"

1) **type_of_values** - **list** or **interval**
2) **css_property** - any CSS property
3) **values_as_string** - if type is **list** the string should contain comma separated values, if type is **interval** the string should look like "{min_value}:{max_value}{units}"

### Examples

CSS properties of the template elements should be randomized where it makes sense:

#### 1. Title block
1) Random font-weight --> Rechnung | **Rechnung**
2) Random text transformation --> Rechnung | RECHNUNG
3) Random text align
4) Random font size from interval between 16 and 25 pt, other units such as px, em are supported
5) Random interval after this block
6) All arbitrary text should be defined written within the content attribute. **Correct**: ```<app-text content="{text}"></app-text>```
**wrong #1:** ```<div>Rechnung</div>```, 
**wrong #2:** ```<app-text content="">{text}</app-text>```

```
    <div
      random-list-font-weight="400, 800"
      random-list-text-transform="capitalize, uppercase"
      random-list-text-align="left, center"
      random-interval-font-size="16:25pt"
      random-interval-padding-bottom="90:140px"
    >
      <app-text content="Rechnung"></app-text>
    </div>
```
