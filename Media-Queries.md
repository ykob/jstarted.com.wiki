基準値は以下を参照している。

1. iPhone6 Plus Portrait
2. iPad Portrait
3. iPad Landscape
4. WXGA (Wide XGA)

上記の数値はsassの変数として定義している。

```
$range-mobile: 414px;
$range-tablet: 768px;
$range-screen-small: 1024px;
$range-screen-large: 1280px;
```

[sass-mediaqueries](https://github.com/paranoida/sass-mediaqueries) を使用して、以下のように記載する。

```
@include max-screen($range-mobile) {
  ...
}
@include screen($range-mobile, $range-tablet) {
  ...
}
@include screen($range-tablet, $range-screen-small) {
  ...
}
@include screen($range-screen-small, $range-screen-large) {
  ...
}
@include min-screen($range-screen-large) {
  ...
}
```