## layout components
### Container
```Vue:ahiahi.vue
<main>
  <Container>
    <h1>Hello, world!</h1>
  </Container>
</main>
```
基本`components/template/*.vue`の`main`タグの下で使う
sidebarがない時は`props`で`isSidebar`に`false`を渡す

### FlexContainer
```Vue:ahiahi.vue
<FlexContainer justifyContent="center" :gap="20">
  <p>ahiahi</p>
  <p>ahiahi</p>
  <p>ahiahi</p>
</FlexContainer>
```
デフォルトで
```CSS:ahiahi.css
.flexContainer {
  display: flex;
  justify-content: flex-start;
  align-items: normal;
  flex-wrap: nowrap;
  flex-direction: row;
  gap: 0px;
}
```
変更したい時は例にならい`props`で指定

### GridContainer
```Vue:ahiahi.vue
<GridContainer :cols="{ base: 1, tablet: 2, pc: 3 }" :gap="20">
  <p>ahiahi</p>
  <p>ahiahi</p>
  <p>ahiahi</p>
</GridContainer>
```

デフォルトで
```CSS:ahiahi.css
.gridContainer {
  display: grid;
  grid-template-columns: repeat(1, minmax(0, 1fr));
  place-items: center;
  gap: 0px;
}
```
変更したい時は例にならい`props`で指定
`cols`, `gap`ともに `object`または`number`で指定