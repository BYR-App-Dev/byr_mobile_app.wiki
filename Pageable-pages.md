这里主要针对Data Models中```PageableListBaseModel```的子类的页面显示。这里我们将主要的功能提取并实现到https://github.com/BYR-App-Dev/byr_mobile_app/blob/master/lib/pages/page_components.dart 。
其中```ScrollableListMixin```是一个接口，包含了一个listview的定义，以及此listview对应的scrollcontroller，除此之外还有订阅滚动事件的```BehaviorSubject```，以及一个截图控制器```ScreenshotController```。

这里我们之所以未把截图控制器单独提出去作为接口而是放到滚动里面做是因为listview这种可滚动的控件，全部内容无法在单页内展示完全，其余部分未加载进内容，所以进行截图需要将他们加载进内存之后再截取，所以在listview这里直接做截图会更容易一些。