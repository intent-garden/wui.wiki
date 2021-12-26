Let's look at the window interface

```c++
enum class WindowType
{
	Frame,
	Dialog
};

class IWindow
{
public:
	virtual bool Init(WindowType type, const Rect &position, const std::wstring &caption, std::function<void(void)> closeCallback, std::shared_ptr<ITheme> theme = nullptr) = 0;
	virtual void Destroy() = 0;

	virtual void AddControl(std::shared_ptr<IControl> control, const Rect &position) = 0;
	virtual void RemoveControl(std::shared_ptr<IControl> control) = 0;

	virtual void Redraw(const Rect &position) = 0;

protected:
	~IWindow() {}

};
```

#### Init method
The Init() method is called only to create a stand-alone window (you cannot call this method when creating a window that is a control in another window).
It is better to call this method after adding all the controls with AddControl().


The purpose of the methods corresponds to their names and is quite obvious; the Redraw method is used by the controls contained in the window to initiate their own redraw. It can also be called by the user.