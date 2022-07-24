## 문제 발견
<p align="center">
 <img width="378" alt="Screenshot 2022-07-20 at 3 26 45 PM" src="https://user-images.githubusercontent.com/42037023/179911924-a5ffda4a-ea41-47e9-b4cd-41bda5bdbf09.png">
</p>

- UI 작업 후 아래의 `에러 로그`를 `Xcode Console` 에서 발견하였다. 그러나 `시뮬레이터 화면 상으로는 문제가 드나보이지는 않았다`.
- StackView 의 Distribution 과 Spacing 속성을 문제의 시작점으로 보고 디버깅을 시작하였다.
- `Spacing 값이 아래의 에러를 발생시킨다는 것을 알게 되었다`.
  - Spacing 값이 1 이상이면 에러가 발생

```Bash
(
    "<NSLayoutConstraint:0x600000e3dd60 'fittingSizeHTarget' UIStackView:0x7fcfce8061b0.width == 0   (active)>",
    "<NSLayoutConstraint:0x600000e3d540 'UISV-canvas-connection' UIStackView:0x7fcfce8061b0.leading == UIButton:0x7fcfcea06420'+30'.leading   (active)>",
    "<NSLayoutConstraint:0x600000e3d590 'UISV-canvas-connection' H:[UIButton:0x7fcfcea1b070'-30']-(0)-|   (active, names: '|':UIStackView:0x7fcfce8061b0 )>",
    "<NSLayoutConstraint:0x600000e3d770 'UISV-fill-equally' UIButton:0x7fcfcea1b070'-30'.width == UIButton:0x7fcfcea06420'+30'.width   (active)>",
    "<NSLayoutConstraint:0x600000e3d7c0 'UISV-spacing' H:[UIButton:0x7fcfcea06420'+30']-(16)-[UIButton:0x7fcfcea1b070'-30']   (active)>"
)

Will attempt to recover by breaking constraint 
<NSLayoutConstraint:0x600000e3d7c0 'UISV-spacing' H:[UIButton:0x7fcfcea06420'+30']-(16)-[UIButton:0x7fcfcea1b070'-30']   (active)>

Make a symbolic breakpoint at UIViewAlertForUnsatisfiableConstraints to catch this in the debugger.
The methods in the UIConstraintBasedLayoutDebugging category on UIView listed in <UIKitCore/UIView.h> may also be helpful.
```

```Swift
// Vertical 스택뷰는 레이블과 Horizontal 스택뷰, 버튼을 가지고 있다.
let vStack = UIStackView(arrangedSubviews: [title, hStack, buttonC])

// Horizontal 스택뷰 안에 버튼 A, B
let hStack = UIStackView(arrangedSubviews: [buttonA, buttonA])

hStack.axis = .horizontal
hStack.distribution = .fillEqually
hStack.spacing = 16 // 🚨 에러 로그를 발생시킴

hStack.snp.makeConstraints { make in
     make.height.equalTo(50) // ❗️ 눈여겨 볼 곳
}

vStack.axis = .vertical
vStack.distribution = .fillProportionally
vStack.spacing = 16

stack.snp.makeConstraints { make in
    make.centerX.equalTo(view.safeAreaLayoutGuide)
    make.horizontalEdges.equalTo(view.safeAreaLayoutGuide).inset(30)
    make.height.equalTo(160)
    make.bottom.equalTo(view.safeAreaLayoutGuide).inset(100)
}
```

## 해결 과정.1
1. `View Debugger` 를 통해 자세한 정보를 얻어보려고 시도했으나 `AutoLayout 과 관련된 경고나 에러를 발견할 수 없었다`.
2. [비슷한 문제 상황에 대한 글](https://stackoverflow.com/a/41762594/12922859)을 찾게 되었고, View 를 만드는 방식에 문제가 있을지 모른다는 힌트를 얻게 된다.
3. 레이아웃 코드를 다시 살펴보았으나 명확한 원인을 찾지 못했다.

## 해결 과정.2
1. [Xcode breakpoints 를 활용하여 AutoLayout 을 디버깅하는 방법](https://nshint.io/blog/2015/08/17/autolayout-breakpoints/)을 찾게 되었다.
2. 해당 방법을 통해 `한가지 힌트`를 얻게 되었다.

```Bash
[Assert] Internal UIKit bug: Should never re-enter -_calculatedSystemLayoutSizeFittingSize:withHorizontalFittingPriority:verticalFittingPriority:hasIntentionallyCollapsedHeight:
```
메시지에서 말하는 `_calculatedSystemLayoutSizeFittingSize` 가 문제의 원인이라고 생각했다. 때문에 해당 `메소드가 실제로 존재하는지 찾아보았다.`

## 해결 과정.3
`UIView.h` 파일에서 `systemLayoutSizeFittingSize` 메소드를 발견하였고 해당 메소드가 내부적으로 `_calculatedSystemLayoutSizeFittingSize` 를 호출한다고 추측했다.

그리고 아래의 로그에서 `fittingSizeHTarget` 라는 키워드와 `width == 0` 를 통해 hStack 의 <ins>너비 계산이 처음에는 0 에서 이후 다른 값으로 변경되어 `_calculatedSystemLayoutSizeFittingSize` 를 중복 호출한다고 가설을 세웠다.</ins>

```Bash
<NSLayoutConstraint:0x600000e3dd60 'fittingSizeHTarget' UIStackView:0x7fcfce8061b0.width == 0   (active)>
```

따라서 System 이 hStack(Horizontal StackView) 의 레이아웃 크기를 결정 과정에서 너비 계산이 중복 실행되는 것이 문제의 원인이라고 가정하고 문제 해결을 접근하였다.

## 해결
`hStack 의 너비를 vStack 의 너비와 동일하게 설정`하였고 그 결과 AutoLayout 에러 로그도 사라지고 화면도 의도한대로 그려졌다.

```Swift
// Vertical 스택뷰는 레이블과 Horizontal 스택뷰, 버튼을 가지고 있다.
let vStack = UIStackView(arrangedSubviews: [title, hStack, buttonC])

// Horizontal 스택뷰 안에 버튼 A, B
let hStack = UIStackView(arrangedSubviews: [buttonA, buttonA])

hStack.axis = .horizontal
hStack.distribution = .fillEqually
hStack.spacing = 16

hStack.snp.makeConstraints { make in
     make.height.equalTo(50)
     make.width.equalTo(vStack) // ✅ hStack 의 너비를 vStack 와 동일하게 설정
}
...
```


## 회고
hStack 의 너비가 처음에는 0 에서 이후 다른 값으로 변경되는 것이 문제의 원인이라고 가정한다면, 처음부터 AutoLayout 을 설정할 때 vStack 의 너비와 동일하게 설정하면 해결할 수 있다고 생각했다. 그리고 아직 문제의 원인을 명확히 파악하지 못했다는 점이 이번 경험의 아쉬움으로 남았다.

그러나 다행인 것은 이번 디버깅 경험을 통해 몇 가지 의문과 추가적인 학습이 필요한 부분을 알게 되었다.

1. System 에서 View 컴포넌트의 Layout 을 설정하는 일은 AutoLayout Engine 의 역할일 것이다. `Engine 의 동작 원리`를 이해한다면 문제의 원인을 명확히 알 수 있지 않을까?
2. Xcode 에러 로그에는 발견되지만, 실제 렌더링된 화면에는 `시각적인 문제가 없다는 점에서 해당 에러는 반드시 해결해야하는가?`
3. 중첩된 StackView 간의 관계를 제대로 파악하지 않고는 디버깅하기가 어렵다. 때문에 `StackView 의 중첩 사용은 지양하는 것이 좋을까?`
4. `Nested 된 StackView` 의 Distribution 속성은 `부모 StackView` 의 Distribution 속성에 영향을 받을 뿐만아니라 Spacing 속성도 함께 영향 받을 수 있다.
