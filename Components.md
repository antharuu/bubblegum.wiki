## Alert

Alerts are a good way to highlight a message.

```html
<p _alert="info">Hello in blue!</p>

<p _alert="dark">Hello in dark!</p>

<p _alert="red">Hello in red!</p>
```

<p _alert="info">Hello in blue!</p>

<p _alert="dark">Hello in dark!</p>

<p _alert="red">Hello in red!</p>

You can use, as often, all colors.

## Button

Of course the buttons are also customizable.

```html
<button _btn="primary">Primary</button>
<button _btn="muted">Muted</button>
<button _btn="red">Red</button>
<button _btn="dark">Dark</button>
```

<button _btn="primary">Primary</button>
<button _btn="muted">Muted</button>
<button _btn="red">Red</button>
<button _btn="dark">Dark</button>

You can have an outlined version.

```html
<button _btn="primary outline">Primary</button>
<button _btn="muted outline">Muted</button>
<button _btn="red outline">Red</button>
<button _btn="dark outline">Dark</button>
```

<button _btn="primary outline">Primary</button>
<button _btn="muted outline">Muted</button>
<button _btn="red outline">Red</button>
<button _btn="dark outline">Dark</button>

You can have a small version.

```html
<button _btn="primary sm">Primary</button>
<button _btn="muted sm">Muted</button>
<button _btn="red sm">Red</button>
<button _btn="dark sm">Dark</button>
```

<button _btn="primary sm">Primary</button>
<button _btn="muted sm">Muted</button>
<button _btn="red sm">Red</button>
<button _btn="dark sm">Dark</button>

Or a large version.

```html
<button _btn="primary lg">Primary</button>
<button _btn="muted lg">Muted</button>
<button _btn="red lg">Red</button>
<button _btn="dark lg">Dark</button>
```

<button _btn="primary lg">Primary</button>
<button _btn="muted lg">Muted</button>
<button _btn="red lg">Red</button>
<button _btn="dark lg">Dark</button>

You can set the full width

```html
<button _btn="primary full">Primary</button>
<button _btn="muted full">Muted</button>
<button _btn="red full">Red</button>
<button _btn="dark full">Dark</button>
```

<button _btn="primary full">Primary</button>
<button _btn="muted full" _margin="t-2">Muted</button>
<button _btn="red full" _margin="t-2">Red</button>
<button _btn="dark full" _margin="t-2">Dark</button>

Of course the usual attributes are available

```html
<button _btn="primary" _font="upper bold" _round="5" _shadow>Primary</button>
```

<button _btn="primary" _font="upper bold" _round="5" _shadow>Primary</button>

## Card

```html

<div _card>
    <img src="https://picsum.photos/900/300" alt="random image">
    <h5>Card title</h5>
    <p>Lorem ipsum dolor sit amet, consectetur [...] Minima, totam?</p>
    <button _btn="primary">See more..</button>
</div>
```

<div _row _justify="center">
    <div _col="6">
        <div _card>
            <img src="https://picsum.photos/900/300" alt="random image">
            <h5>Card title</h5>
            <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Ab aspernatur, atque cum error, est, incidunt laudantium maiores minus molestias obcaecati qui quia quod repellendus sequi tempora vero voluptates! Minima, totam?</p>
            <button _btn="primary">See more..</button>
        </div>
    </div>
</div>

## Navigation

### Breadcrumb

```html

<div _breadcrumb="light">
    <a href="#">Link</a>
    <a href="#">Link 2</a>
    <a href="#">Link 3</a>
    <a href="#">Link 4</a>
</div>
```

<div _row _justify="center">
    <div _col="6">
        <div _breadcrumb="light">
            <a href="#">Link</a>
            <a href="#">Link 2</a>
            <a href="#">Link 3</a>
            <a href="#">Link 4</a>
        </div>
    </div>
</div>

### Navbar

```html

<div _navbar="dark" _font="pink">
    <div _row>
        <div>
            <a href="#" _brand>Bubblegum</a>
            <a href="#">Link</a>
            <a href="#">Link 2</a>
            <a href="#">Link 3</a>
            <a href="#">Link 4</a>
        </div>
        <div>
            <a href="#">Link</a>
            <a href="#">Link 2</a>
            <a href="#">Link 3</a>
            <a href="#">Link 4</a>
        </div>
    </div>
</div>
```

<div _navbar="dark" _font="pink">
    <div _row>
        <div>
            <a href="#" _brand>Bubblegum</a>
            <a href="#">Link</a>
            <a href="#">Link 2</a>
            <a href="#">Link 3</a>
            <a href="#">Link 4</a>
        </div>
        <div>
            <a href="#">Link</a>
            <a href="#">Link 2</a>
            <a href="#">Link 3</a>
            <a href="#">Link 4</a>
        </div>
    </div>
</div>

## Progress

```html
<div _progress>
    <div style="width: 45%"></div>
</div>

<div _progress="red">
    <div style="width: 45%"></div>
</div>

<div _progress="pink" _bg="dark">
    <div style="width: 45%"></div>
</div>
```

<div _progress>
    <div style="width: 45%"></div>
</div>

<div _progress="red">
    <div style="width: 45%"></div>
</div>

<div _progress="pink" _bg="dark">
    <div style="width: 45%"></div>
</div>

## Table

```html

<table _table>
    <tr>
        <td>Row 1</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 2</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 3</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
</table>
```

<table _table style="border: none;">
    <tr>
        <td style="border: none;">Row 1</td>
        <td style="border: none;">Col 2</td>
        <td style="border: none;">Col 3</td>
    </tr>
    <tr>
        <td style="border: none;">Row 2</td>
        <td style="border: none;">Col 2</td>
        <td style="border: none;">Col 3</td>
    </tr>
    <tr>
        <td style="border: none;">Row 3</td>
        <td style="border: none;">Col 2</td>
        <td style="border: none;">Col 3</td>
    </tr>
</table>

```html

<table _table="striped">
    <tr>
        <td>Row 1</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 2</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 3</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
</table>
```

<table _table="striped">
    <tr>
        <td style="border: none;">Row 1</td>
        <td style="border: none;">Col 2</td>
        <td style="border: none;">Col 3</td>
    </tr>
    <tr>
        <td style="border: none;">Row 2</td>
        <td style="border: none;">Col 2</td>
        <td style="border: none;">Col 3</td>
    </tr>
    <tr>
        <td style="border: none;">Row 3</td>
        <td style="border: none;">Col 2</td>
        <td style="border: none;">Col 3</td>
    </tr>
</table>

```html

<table _table="bordered">
    <tr>
        <td>Row 1</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 2</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 3</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
</table>

```

<table _table="bordered">
    <tr>
        <td>Row 1</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 2</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 3</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
</table>

```html

<table _table="bordered hover">
    <tr>
        <td>Row 1</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 2</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 3</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
</table>

```

<table _table="bordered hover">
    <tr>
        <td>Row 1</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 2</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 3</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
</table>

```html

<table _table="bordered compact">
    <tr>
        <td>Row 1</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 2</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
    <tr>
        <td>Row 3</td>
        <td>Col 2</td>
        <td>Col 3</td>
    </tr>
</table>

```

<table _table="bordered compact">
    <tr>
        <td style="padding: 2.5px;">Row 1</td>
        <td style="padding: 2.5px;">Col 2</td>
        <td style="padding: 2.5px;">Col 3</td>
    </tr>
    <tr>
        <td style="padding: 2.5px;">Row 2</td>
        <td style="padding: 2.5px;">Col 2</td>
        <td style="padding: 2.5px;">Col 3</td>
    </tr>
    <tr>
        <td style="padding: 2.5px;">Row 3</td>
        <td style="padding: 2.5px;">Col 2</td>
        <td style="padding: 2.5px;">Col 3</td>
    </tr>
</table>