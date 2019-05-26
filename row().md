# row()

Create a grid row using `display: flex`. The row() needs exactly the gap that will be used for the columns to adjust correctly the row disposition. If no `$grid` passed, will use the global default `$just-grid` map.

## Arguments

| Name  | Type | Default    | Description                       |
| ----- | ---- | ---------- | --------------------------------- |
| $grid | map  | $just-grid | Used to define the gap to the row |

## Example

SCSS:

```scss
.element1 {
    @include row();
}

$grid: (gap: 5rem);
.element2 {
    @include row($grid);
}
```

CSS output:

```css
.element1 {
    display: flex;
    flex-wrap: wrap;
    margin-left: -1rem;
}

.element2 {
    display: flex;
    flex-wrap: wrap;
    margin-left: -5rem;
}
```