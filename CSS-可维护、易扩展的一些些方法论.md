# 背景
近期团队内组织了 clean code 的分享，被安排分享了相关 CSS 主题的分享。
其实想来从接触前端以来，对 css 没有怎么重视过，是由必要耐下心来去看看相关的方法论了，应该更严谨，有思考的去学习一下

# 前言
本文参考了几篇 blog 和相应理论的官网，并结合自身项目里的代码给出例子，帮助更好理解四个特性、三个理论。

CSS 代码想要可维护、易扩展需要满足四个特性：语义话、隔离性、复用性、继承性。本文会介绍 BEM、OOCSS、ITCSS 三个理论，并阐述这三个理论如何做到上面四个特性（三个理论对四个特性有不同程度的辅助，不是一一对应的），最后进行总结。

# [BEM](https://getbem.com/)
一套 self-documenting 的命名规范，它的全称是 “Block Element Modifier”， 也就是用这三个部分组合命名 class 的选择器。

## BEM Block（块）
可以是独立的模块，独立的组件，使用 block 名称命名组件最外层元素的 class 选择器（.block{}）。每个block 选择一个独一无二的 namespace，避免与其他 block 命名重复。
1. block element modifier包含多个单词时, 用一个中划线-链接
```html
<div className="header-wrapper"></div>
<div className="wrapper"></div>
<div className="container"></div>
<div className="header"></div>
```
## BEM Element（元素）
2. Element 和 Block 之间使用两个下划线 __ 连接
```html
<div className="block__title"></div>
<div className="wrapper__content"></div>
<div className="wrapper__content-title"></div>
<div className="container__footer"></div>
```
## BEM Modifier（修饰符）
3. element和modifier用双中划线--链接
```less
.hero {
  padding-top: 60px;
  padding-bottom: 60px;// 其他样式

  &--centered {
    padding-top: 40px;
    padding-bottom: 40px;
    text-align: center;
  }
}
```
```html
<div className="hero"></div>
<div className="hero hero--centerd"></div>
```

如此大大降低了协作沟通成本。后续维护时不会因为类名混乱、类名散落各地等原因不敢改老的样式代码。而且后续的开发过程，也能够更加清晰代码结构，更加严谨的写css代码。

## Q&A
### 1. 如果我的块结构复杂，并且其元素是嵌套的，我该怎么办？`block__elem1__elem2__elem3`
  
According to the BEM method, block structure should be flattened; you do not need to reflect the nested DOM structure of the block. （根据BEM方法，块状结构应展平;你不需要反映块的嵌套 DOM 结构）
  
  所以类名应该是这样的
```less
.block {}
.block__elem1 {}
.block__elem2 {}
.block__elem3 {}
```
  然而 DOM 结构可能是嵌套的
```html
<div class='block'>    
  <div class='block__elem1'>        
    <div class='block__elem2'>             
      <div class='block__elem3'></div>    
    </div>   
  </div>
</div>
```
```html
<div class='block'>    
  <div class='block__elem1'>        
    <div class='block__elem2'></div>   
  </div>
  <div class='block__elem3'></div>
</div>
```
  它使得 element 仅依赖于 block。因此，在对界面进行更改时，可以轻松地将它们跨块移动。DOM 结构的更改不需要对 CSS 代码进行相应的更改。
```less
// good case
.block {
  &__elem1 {}
  &__elem2 {}
  &__elem3 {}
}
```
```less
// bad case
.block {
  &__elem1 {
    &__elem2 {
      &__elem3 {}
    }
  }
}
```
  
### 2. BEM 建议像这样修改块`<div class="block block--mod">`。为什么不使用`<div class="block mod">`？这样很容易通过组合选择器定义它的CSS属性`.block.mod`
  
  第一：同一个 DOM 节点上混合多个 `block` 和 `element`，我们需要确保修饰符只影响它所属的 `block` 或 `element`
```html
<div class="menu__item button"></div>

<div class="menu__item button active"></div> 
```
  在这种情况下，向它们添加修饰符会影响两者。无法区分是 `menu__item--active` 还是 `button--active`。
  
  第二：组合选择器比单个类选择器优先级更高。已有 `.button.active` 的情况下，再定义 `.header.active` 就可能会遇到问题
```html
<div class="header">
  <div class="button active"></div>
</div>
```
  
  第三：可以清楚地看到块结构。很容易识别出一个块及其修饰符。
```html
<div class="block mod"></div>
```
  在这种情况下，我们无法识别这里是否有一个块和一个修饰符或 2 个块的混合。
  
### 3. 将修饰符命名为CSS中对应的样式好吗？`.block__element--border-bottom-5px`
  
  当组件的视图发生更改时，不仅需要修复 CSS，还需要修复选择器。鼓励使用能描述内容本质的类名，而不是那些只是描述其外在表象的值。(不过我认为这个可以排除  mixins，本身这部分不会经常改动）
  
  - bad case
    - 你完全看不出这段代码的内容是什么
    - 散落在代码的任何地方（不好查找，不敢改动）
```html
<div class="red pull-left">
<div class="grid row">
<div class="col-xs-4">
```

# [OOCSS](https://github.com/stubbornella/oocss/wiki)
全称是 Objected Oriented CSS ，即 “面向对象的 CSS”。

与其他面向对象的编程语言一样，OOCSS 的目的是鼓励代码复用，实现更快、更高效且易维护的样式表。

## 两个主要原则
### 1.1 结构与皮肤分离（SEPARATION OF STRUCTURE FROM SKIN）
- 举个例子1
  比如写一个 Button 组件，它的样式可以由两类共同组成：结构类样式（object class）和皮肤类样式（skin class）。

  结构类样式包含：`.btn` `.btn--size-xs` `.btn--size-sm` `.btn--size-md` 等。必须要保持它样式的单一目的，才能实现最大化复用。

  皮肤类样式包含：`.btn--circle` `.btn--filled` `.btn--text` `.btn--link` `.btn--loading` `.btn--block`。
  
  按照当下流行的组件化思想，以 React 项目为例，会将 .btn 做成一个按钮组件，然后 .btn--circle .btn--loading .btn--size-xs .btn--size-md 等等都是这个按钮组件的 props (modifier)，不过在处理 CSS 样式时，仍然将样式按照结构与皮肤两类分离，因为这是最实用的两类。
```tsx
const classes = clsx(
    "btn",
    {
      "btn--circle": circle,
      "btn--loading": loading,
      `btn--${size}`: size,
    },
    className
  );
```
```less
// button.less

.btn {
  .btn();

  .btn-size(xs);
  .btn-size(sm);
  .btn-size(md);
  .btn-size(lg);
  .btn-size(xl);

  &--circle {
    border-radius: 50%;
  }

  &--text {
    ...
  }

  &--link {
   ...
  }

  &--loading {
    position: relative;

    &:not([disabled]) {
      pointer-events: none;
    }
  }

  &[disabled] > * {
    pointer-events: none;
  }
}
```

```less
// mixin.less => mixin for button

.btn() {
  display: inline-block;
  position: relative;
  white-space: nowrap;
  text-align: center;
  cursor: pointer;
  user-select: none;
  outline: none; 
  ...
}

.btn-size(@size) {
  &--size-@{size} {
    ....
  }
  ...
}
```

核心目的就是保持结构类样式的单一目的，可以给后面复用，提高 css 的复用性

### 1.2 容器和内容分离（SEPARATION OF CONTAINERS AND CONTENT）
分离容器样式和内容样式。不要让外层容器干涉嵌套部分的样式，而嵌套部分也不要依赖它外层容器的样式。

这里经过很多地方的实践，其实他不是绝对的。父子选择器写样式覆盖的情况是有适用场景的。
比如 container 有两个状态，编辑态和展示态，在编辑态和展示态的情况下，子组件的样式不一样。
```jsx

const container = styled.div`
balabala
${(edit) => css``}
${(!edit) => css``}
`
```

总结来说这个理论强调css 的复用性，做好结构类样式和皮肤类型样式，进行一个组合。做好开闭原则，不要轻易改动结构类样式，可以通过--modify 等去新增皮肤类样式来支持迭代

# [ITCSS](https://speakerdeck.com/dafed/managing-css-projects-with-itcss)
写 CSS 的时候，可能会用到它的继承、级联、组合特性来控制它的优先级。但是由于 CSS 的特性，这些规则非常松散，且高度依赖 dom 结构层级，进而导致很多陷阱或者发生非开发者所意料的样式问题。糟糕的 dom 结构加上继承/级联/!important样式会导致大量的浪费或冗余。

It doesn’t matter how well-considered your source order is; how well you’re utilising the cascade; what naming conventions you use; specificity can undo everything.（不管你的代码结构层级考虑得有多周到;你对级联的利用有多好;使用什么命名约定;特异性可以撤销一切。）

ITCSS 全称是 Inverted Triangle CSS，将 CSS 按照倒置三角形管理的方法。分成 7 层，分别是 Settings、Tools、Generic、Base、Objects、Components 和 Trumps。每一层基于权重、复用性等因素考量放置不同的样式：越基础、权重越低、复用性越强的样式越要往上层放置；反之，越特殊，权重越高，复用性越弱的样式越要往下层放置。（这里缺个图）

1. 通用的 => 明确的
2. 波及广泛 => 局部的 
3. 低特化 => 高特化

```less
@import 'settings.colors'; // Settings Layer

@import 'tools.mixins';  // Tools Layer

@import 'generic'; //  Generic Layer

@import 'base'; // Base Layer

@import 'objects.buttons'; // Objects Layer

@import 'components.header'; // Components Layer

@import 'pages.CRUD';  //  Pages Layer

@import 'trumps'; // Trumps Layer
```

总结来说就是通过分类 css 类别，每层维护不同的css，使得每次继承，复用更安全。


# 总结
BEM 帮助 CSS 保持语义化、隔离性的特性，OOCSS 帮助 CSS 保持复用性的特性，ITCSS 帮助 CSS 保持复用性、继承性的特性。但是总体三个理论对四个特性有不同程度的辅助，进而保障 CSS 代码的可维护和可拓展，保障团队协作的安全性。

三个理论体现的几个原则
1. 单一职责原则：每个 CSS 都只做单一的责任（比如 .btn--size）。特别是结构类样式，必须要保持它样式的单一目的，才能实现最大化复用。
2. 开闭原则：如果没有明确的目标，不要直接对已有的结构类(object class)修改，最好新增结构类或者通过 BEM modifier 扩展皮肤类(skin class)。
3. DRY原则：将有意义的重复规范化和抽象化（比如居中、flex布局等等）。







