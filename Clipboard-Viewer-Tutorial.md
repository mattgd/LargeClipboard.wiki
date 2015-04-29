The following is a tutorial on hooking into the Windows clipboard using Clipboard Viewers in C#.

In order to hook into the Windows clipboard, you need to make use of the DllImport attribute. Unfortunately, there is no way to apply it to multiple methods, so for every method that requires it, you must declare the attribute.

In order to access the Windows clipboard, you must hook into the WIN32 API (this holds most of the functions of Windows).

First, we must create a function called `SetClipboardViewer` which takes an integer parameter. This will be used to register the application as a clipboard viewer.

`[DllImport("User32.dll")]`

`protected static extern int SetClipboardViewer(int hWndNewViewer);`

By hooking into this function, when the user copies an item to the Clipboard, Windows will notify our application's Clipboard Viewer by sending the `WM_DRAWCLIPBOARD` message. There is [a table that lists all of the possible Windows messages](http://www.pinvoke.net/default.aspx/Constants/WM.html), which may help you understand them better.

After we hook into the SetClipboardViewer function, we must override the `WndProc` (Windows Process) method, and add the Windows message constants that the clipboard will use (for now, just the `WM_DRAWCLIPBOARD`).


    protected override void WndProc(ref Message m) {
		  	const int WM_DRAWCLIPBOARD = 0x308;
		  	const int WM_CHANGECBCHAIN = 0x030D;
		 	
		  	switch(m.Msg) {
		    	case WM_DRAWCLIPBOARD:
		      		DisplayClipboardData();
		      		SendMessage(nextClipboardViewer, m.Msg, m.WParam, m.LParam);
		    		break;
		 
		    	case WM_CHANGECBCHAIN:
		    		if (m.WParam == nextClipboardViewer) {
		    			nextClipboardViewer = m.LParam;
		    		} else {
		    			SendMessage(nextClipboardViewer, m.Msg, m.WParam, m.LParam);
		    		}
		    		break;
		    	default:
		      		base.WndProc(ref m);
		    		break;
		  	}
		  	if (m.Msg == WM_HOTKEY_MSG_ID) {
				HandleHotkey();
			}  
            base.WndProc(ref m);
    }