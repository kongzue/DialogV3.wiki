# 构造方法
### 创建方法
```
build(@NonNull AppCompatActivity context)
```
### 创建并启动方法
```
show(@NonNull AppCompatActivity context, String title, String message)
show(@NonNull AppCompatActivity context, int titleResId, int messageResId)
show(@NonNull AppCompatActivity context, String title, String message, String okButton)
show(@NonNull AppCompatActivity context, int titleResId, int messageResId, int okButtonResId)
show(@NonNull AppCompatActivity context, String title, String message, String okButton, String cancelButton)
show(@NonNull AppCompatActivity context, int titleResId, int messageResId, int okButtonResId, int cancelButtonResId)
show(@NonNull AppCompatActivity context, String title, String message, String okButton, String cancelButton, String otherButton)
show(@NonNull AppCompatActivity context, int titleResId, int messageResId, int okButtonResId, int cancelButtonResId, int otherButtonResId)
```
相关名词和解释

|  名词  |   解释  |
|--------|--------|
|   context   |  上下文索引，此处必须使用AppCompatActivity子类  |
|   ***ResId   |  通过资源id引用文本，例如R.string.xxx  |

### 提供的公开方法

|  方法名  |   解释  |
|--------|--------|
|bindView(View rootView) |请勿自行调用，此功能用于绑定Dialog组件以及事件重绑定|
|refreshView() |刷新重载整个界面，一般会自动执行，无需手动调用|
|show() |使用build(...)创建方法创建时需要额外手动使用show()方法启动对话框|
|getTitle()及setTitle(...) |获取或设置标题，支持使用资源id直接引用文本|
|getMessage()及setMessage(...) |获取或设置内容，支持使用资源id直接引用文本|
|getOkButton() |获取确定按钮文本|
|setOkButton(String okButton) |设置确定按钮文本|
|setOkButton(int okButtonResId) |使用资源id直接引用文本设置确定按钮文本|
|setOkButton(String okButton, OnDialogButtonClickListener onOkButtonClickListener) |使用资源id直接引用文本设置确定按钮文本|
