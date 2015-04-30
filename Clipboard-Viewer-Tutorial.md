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

In the `DisplayClipboardData` method, you can really do whatever you would like with the data, but I will show you how to obtain the Clipboard data.

In order to get the Clipboard data, we just create an `IDataObject`. Using this object, we can access the Clipboard data using the `Clipboard.GetDataObject` method. Obtaining the Clipboard data can throw and exception, so it is recommended that you wrap this code in a try/catch statement.

    IDataObject iData = new DataObject();
    iData = Clipboard.GetDataObject();

In the program that I created, I was saving the Clipboard data in one of two RichTextBoxes, but for the sake of this tutorial, I will demonstrate how to save the Clipboard data in only one of them.

I accessed the RichTextBox component in my Form using: `RichTextBox clipboard = clipboard1;`

The Clipboard data can be of a couple of types for a RichTextBox. It can be in Rich Text Format, or Text. By using the `iData.GetDataPresent` method, and specifying the data format (either `DataFormats.Rtf`, or `DataFormats.Text`), we can properly save the Clipboard data.

Below is the full `DisplayClipboardData` method.

    void DisplayClipboardData() {
  			try {
  				IDataObject iData = new DataObject();
	  			iData = Clipboard.GetDataObject();
	  			
	  			RichTextBox clipboard = clipboard1;
	  			
	  			if (iData.GetDataPresent(DataFormats.Rtf)) {
	  				clipboard.Text = (string) iData.GetData(DataFormats.Rtf);
	  			} else if (iData.GetDataPresent(DataFormats.Text)) {
	  				clipboard.Text = (string) iData.GetData(DataFormats.Text);
	  			} else {
	  				clipboard.Text = "";
	  			}
  			} catch(Exception e) {
  				MessageBox.Show(e.ToString());
  			}
    }

Now that we have the entire `WM_DRAWCLIPBOARD` Windows message case setup, we can implement the `WM_CHANGECBCHAIN` message. This message is broadcast when a new window is requesting the clipboard viewer. Each time this happens, the handle is saved to the new window (so that the window Clipboard is always accessible).

At the top of the class, we must implement two new functions: the ChangeClipboardChain function, and the SendMessage function. As we were required to do earlier, we have to make use of the DllImport attribute. The set functions can be used as follows:

    [DllImport("User32.dll", CharSet=CharSet.Auto)]
    public static extern bool ChangeClipboardChain(IntPtr hWndRemove, IntPtr hWndNewNext);
  		
    [DllImport("user32.dll", CharSet=CharSet.Auto)]
    public static extern int SendMessage(IntPtr hwnd, int wMsg, IntPtr wParam, IntPtr lParam);


Now, we must define the `WM_CHANGECBCHAIN` constant to the `WndProc` method. This is `const int WM_CHANGECBCHAIN = 0x030D;`

We also need to add the case for the `WM_CHANGECBCHAIN` Windows message.

    case WM_CHANGECBCHAIN:
        if (m.WParam == nextClipboardViewer) {
	        nextClipboardViewer = m.LParam;
	    } else {
	        SendMessage(nextClipboardViewer, m.Msg, m.WParam, m.LParam);
	    }
	    break;

And finally, here is the entire `WndProc` method.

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
            base.WndProc(ref m);
    }

That's it! You are now retrieving and displaying the Windows Clipboard data in your application. Best of luck with with your bigger and better programming endeavors!