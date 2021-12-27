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

	virtual void Redraw(const Rect &position, bool clear = false) = 0;

protected:
	~IWindow() {}

};
```

#### Init method
The Init() method is called only to create a stand-alone window (you cannot call this method when creating a window that is a control in another window).
It is better to call this method after adding all the controls with AddControl().
The method accepts the following arguments:
 - type - A window type defined by the WindowType enumeration. Frame is a resizable window, Dialog is a fixed-size window for creating dialogs.
 - position - The position of the window on the screen.
 - caption - Window title.
 - closeCallback - Callback called when the window is closed or the Destroy() method is called.
 - theme - Personal window theme. If you leave nullptr the current application theme will be applied.

#### Destroy method
The Destroy() method is called when the window is closed by the user or when the window becomes unnecessary. When this method is called, the window releases its child controls and starts its destruction in the operating system. If the window is needed again, AddControl() and Init() must be called.

#### AddControl method
The AddControl() method is called when you want to add a control to a window.
The method accepts the following arguments:
 - control - the element you want to add to the window. The window remembers the shared pointer to this control, and will forget it when RemoveControl() or Destroy() is called. This way you don't have to worry about storing window children anywhere else.
 - position - position of the control in the window. Rect contains 4 parameters - left, top, right and bottom

#### Redraw method
The Redraw() method is used by the controls contained in the window to initiate their own redraw. It can also be invoked by the user to force a rectangular part of the window to update the position defined by the position parameter. The parameter clear defines whether it is necessary to clear when redrawing.