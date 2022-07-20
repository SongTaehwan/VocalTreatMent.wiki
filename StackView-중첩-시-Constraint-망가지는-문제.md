### 문제 발견
- UI 작업 후 아래의 `에러 로그`를 `Xcode Console` 에서 발견하였다. 그러나 `시뮬레이터 화면 상으로는 문제가 드나보이지는 않았다`.
- StackView 의 Distribution 과 Spacing 속성을 문제의 시작점으로 보고 디버깅을 시작하였다.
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


### 디버깅 과정
1. `View Debugger` 를 통해 자세한 정보를 얻어보려고 시도했으나 `AutoLayout 과 관련된 경고나 에러를 발견할 수 없었다`.
2. [비슷한 문제 상황에 대한 글](https://stackoverflow.com/a/41762594/12922859)을 찾게 되었고, View 를 만드는 방식에 문제가 있을지 모른다는 힌트를 얻게 된다.
3. 결국 레이아웃 코드를 다시 살펴보았다.

### 원인
```Swift
		let timeControlStack = UIStackView(arrangedSubviews: [plusButton, minusButton])

		timeControlStack.axis = .horizontal
		timeControlStack.distribution = .fillEqually
		timeControlStack.spacing = 16

		timeControlStack.snp.makeConstraints { make in
			make.height.equalTo(50)
		}

		self.changeTimeLabel()
		timeLabel.textAlignment = .center

		playButton.setTitle("Play", for: .normal)
		playButton.layer.cornerRadius = 10
		playButton.isEnabled = time > 0
		playButton.backgroundColor = playButton.isEnabled ? .systemGreen : .systemGray4

		let stack = UIStackView(arrangedSubviews: [timeLabel, timeControlStack, playButton])

		stack.axis = .vertical
		stack.distribution = .fillProportionally
		stack.spacing = 16

		view.addSubview(stack)

		stack.snp.makeConstraints { make in
			make.centerX.equalTo(view.safeAreaLayoutGuide)
			make.horizontalEdges.equalTo(view.safeAreaLayoutGuide).inset(30)
			make.height.equalTo(160)
			make.bottom.equalTo(view.safeAreaLayoutGuide).inset(100)
		}
```

### 시도

### 해결

### 회고