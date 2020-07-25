### Screen Class

Official docs:  
https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.screen

Source code:  
https://github.com/dotnet/winforms/blob/master/src/System.Windows.Forms/src/System/Windows/Forms/Screen.cs


### SystemInformation.VirtualScreen

Official docs:  
https://docs.microsoft.com/en-us/dotnet/api/system.windows.forms.systeminformation.virtualscreen

With multiple monitors, it gets the bounds of the virtual screen using [GetSystemMetrics](https://docs.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getsystemmetrics) with SM_CXVIRTUALSCREEN, etc.
[https://github.com/dotnet/winforms/.../src/System.Windows.Forms/src/System/Windows/Forms/SystemInformation.cs#L570](https://github.com/dotnet/winforms/blob/master/src/System.Windows.Forms/src/System/Windows/Forms/SystemInformation.cs#L570)

Q&A:  
https://stackoverflow.com/questions/1317235/c-get-complete-desktop-size