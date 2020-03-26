1. In your class, declare an external function like this :
<pre><code>
[DllImport("TW_8035_DLL.dll", CallingConvention = CallingConvention.
extern public static bool serialPortConnectWrapper(IntPtr hWnd, IntPtr portNo);
// See the example ExternDllDefine.cs file.
</pre></code>
2. In your class, declare an data struct like this :
<pre><code>
public struct TW_8035_ImageDa ta
[MarshalAs(UnmanagedType.U1, SizeConst =
public byte FPS;
[MarshalAs(UnmanagedType.U2, SizeConst =
public ushort ImageWidth;
[MarshalAs(UnmanagedType.U2, SizeConst =
public ushort ImageHeight;
[MarshalAs(Unmanag edType.U2, SizeConst = 2)]
public ushort VCM;
[MarshalAs(UnmanagedType.R4, SizeConst =
public float TempSensor;
[MarshalAs(UnmanagedType.U2, SizeConst =
public ushort TempMcu;
[MarshalAs(UnmanagedType.U2, SizeConst =
public ushort TempBoard;
[MarshalAs(UnmanagedType.
public UInt32 cnt;
[MarshalAs(UnmanagedType.ByValArray, SizeConst =
public ushort[] ImageData;
[MarshalAs(UnmanagedType.U2, SizeConst =
public ushort T_Data1;
[M arshalAs(UnmanagedType.U2, SizeConst = 2)]
public ushort T_Data2;
[MarshalAs(UnmanagedType.U2, SizeConst =
public ushort T_Data3;
} // Important! : The data structure should be the same as above
</code></pre>

3. To get the serial port list, write :
<pre><code>
IntPtr ip = new IntPtr();
ip = getPortListForCSharp(1);
String str = Marshal.PtrToStringUni(ip);
String[] stk = str.Split('|');
foreach (var word in stk)
{
    if (word.Length != 0)
    String deviceName = "TW8035 " + ((i++) + 1);
    dic. Add(deviceName, word);
    comboPort.Items.Add(deviceName);
}
</pre></code>

4. To connect TW8035 call serialPortConnectWrapper function, like this :
<pre><code>
HandleRef hr;
hr = new HandleRef(this, this.Handle);
serialPortConnectWrapper(hr.Handle /* intPtr */,
                         Marshal.StringToBSTR(portName/* “COM7” */));
</pre></code>

5. Our API sends data in events Write windows proc function like this :
<pre><code>
protected override void WndProc(ref Message m)
{
    switch(m.msg)
    {
        case WM_COMM_RX_DATA : // Image Data received. ID : 0x 4011
            TW_8035_ImageData t = (TW_8035_ImageData)Marshal.PtrToStructure(m.LParam,
                                   typeof(TW_8035_ImageData));
            t cnt ; // Received count
            t. ImageData ; // Received image [4800[
            // For more information, watch 8035_API_DEF.h
        break;
    }
}
</pre></code>