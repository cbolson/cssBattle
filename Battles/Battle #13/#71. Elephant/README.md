# #71. Elephant

Challenge: <https://cssbattle.dev/play/71>

## Result

<table>
	<tr>
		<th width="50%">User Submission</th>
		<th width="50%">Target</th>
	</tr>
	<tr>
		<td width="50%" align="center">
			<img src="./user.png" alt="User Submission" width="100%">
		</td>
		<td width="50%" align="center">
			<img src="./target.png" alt="Target" width="100%">
		</td>
	</tr>
</table>

## Code

```html
<h1><p><dl><h1>
<style>
* {
  margin: 1em;
  --b: 9q, #0b2429 40px, #1a4341;
  background: radial-gradient(4q var(--b)) -2% var(--a, /51%);
}
& > * {
  margin: -32;
  padding: 44 94;
  --b: 9q, transparent 42q, #998235;
  * {
    height: 180;
    border-radius: 2in;
    --a:;
  }
  p {
    --b: at top, transparent 10q, #998235 0 5vw, #1a4341;
    --a: 95q / 63q;
    + * {
      --b: at bottom, transparent 42q, #fff 0 63q, transparent;
      --a: 74q;
      margin: -69% 6;
    }
  }
}
</style>
```

## Prettified code

```html
<h1><p><dl><h1>
<style>
* {
  margin: 1em;
  --b: 9q, #0b2429 40px, #1a4341;
  background: radial-gradient(4q var(--b)) -2% var(--a, /51%);
}
& > * {
  margin: -32;
  padding: 44 94;
  --b: 9q, transparent 42q, #998235;
  * {
    height: 180;
    border-radius: 2in;
    --a:;
  }
  p {
    --b: at top, transparent 10q, #998235 0 5vw, #1a4341;
    --a: 95q / 63q;
    + * {
      --b: at bottom, transparent 42q, #fff 0 63q, transparent;
      --a: 74q;
      margin: -69% 6;
    }
  }
}
</style>
```
