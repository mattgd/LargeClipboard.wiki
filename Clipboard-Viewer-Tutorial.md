The following is a tutorial on hooking into the Windows clipboard using Clipboard Viewers in C#.

In order to hook into the Windows clipboard, you need to make use of the DllImport attribute. Unfortunately, there is no way to apply it to multiple methods, so for every method that requires it, you must declare the attribute.

In order to access the Windows clipboard, you must hook into the WIN32 API (this holds most of the functions of Windows).

First, we must create a function called `SetClipboardViewer` which takes an integer parameter. This will be used to register the application as a clipboard viewer.

`[DllImport("User32.dll")]`

`protected static extern int SetClipboardViewer(int hWndNewViewer);`

By hooking into this function, when the user copies an item to the Clipboard, Windows will notify our application's Clipboard Viewer by sending the `WM_DRAWCLIPBOARD` message. There is [a table that lists all of the possible Windows messages](http://www.pinvoke.net/default.aspx/Constants/WM.html), which may help you understand them better.

After we hook into the SetClipboardViewer function, we must override the `WndProc` (Windows Process) method. First, we should add the Windows message constant that the clipboard will use (`WM_DRAWCLIPBOARD`). The method below uses a switch statement, because we will be adding another functionality into the application later in the tutorial.

Inside the `WM_DRAWCLIPBOARD` case, we must:
- call the method to do what we would like with the Clipboard data
- send Windows a message to register a new Clipboard Viewer (which I will get into later in the tutorial)

        protected override void WndProc(ref Message m) {
		  	const int WM_DRAWCLIPBOARD = 0x308;
		 	
		  	switch(m.Msg) {
		    	case WM_DRAWCLIPBOARD:
		      		DisplayClipboardData();
		      		SendMessage(nextClipboardViewer, m.Msg, m.WParam, m.LParam);
		    		break;
		    	default:
		      		base.WndProc(ref m);
		    		break;
		  	}
        }