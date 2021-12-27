IControl - describes the minimum program interface for any control. This interface is implemented to some extent by any control or window (since a window is also a control).
Let's look at the control interface

```c++
class IControl
{
public:
	virtual void Draw(Graphic &gr) = 0;

	virtual void ReceiveEvent(const Event &ev) = 0; /// Events from parent window

	virtual void SetPosition(const Rect &position) = 0;
	virtual Rect GetPosition() const = 0;

	virtual void SetParent(std::shared_ptr<Window> window) = 0;
	virtual void ClearParent() = 0;

	virtual void SetFocus() = 0;
	virtual bool RemoveFocus() = 0; /// Returns false if the control changes focus within its internal controls
	virtual bool Focused() const = 0; /// Returns true if the control is focused
	virtual bool Focusing() const = 0; /// Returns true if the control receives focus

	virtual void UpdateTheme(std::shared_ptr<ITheme> theme = nullptr) = 0;

	virtual void Show() = 0;
	virtual void Hide() = 0;
	virtual bool Showed() const = 0;

	virtual void Enable() = 0;
	virtual void Disable() = 0;
	virtual bool Enabled() const = 0;

protected:
	~IControl() {}

};
```

#### Draw method
The Draw() method implements the drawing of each specific Control. This method is called by the window containing the control. The containing window passes its graphical context for drawing as a parameter.

#### ReceiveEvent method
The ReceiveEvent() method, like the Draw() method, is called by the containing control window. Through this method the window transmits events received from user, system or internal.

#### SetPosition method
The SetPosition() method sets the position and size of the control on the parent window, or, if the control is an free window, the position of the window on the screen.

#### GetPosition method
The method returns the current position and size of Control.

#### SetParent method
The method is required to save shared_ptr to the containing control window. This method should not be called directly by the user, because it is called via AddControl() of the window containing control.

#### ClearParent method
The ClearParent() method is called when the Control is removed from the window. This method should not be called directly by the user, because it is called via RemoveControl() of the window containing control.