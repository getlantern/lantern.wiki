**中文版** [遇到问题：无法将蓝灯设置为系统代理](https://github.com/getlantern/lantern/wiki/%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98%EF%BC%9A%E6%97%A0%E6%B3%95%E5%B0%86%E8%93%9D%E7%81%AF%E8%AE%BE%E7%BD%AE%E4%B8%BA%E7%B3%BB%E7%BB%9F%E4%BB%A3%E7%90%86)

When you saw this alert, it's usually security software on your PC locked your system proxy settings. Please make sure not to prevent Lantern from changing proxy settings on whichever security software you are using. If you are on corporate network, network administrator may enforce policy on all computers too.

Make sure you can change system proxy from Settings (or Control Panel on earlier Windows versions). Here's a screenshot on Windows 10. Change it, quit and open Settings again to make sure your change take effect. Until it succeeds, Lantern won't be able to function as expected.

![image](https://user-images.githubusercontent.com/22091642/42865616-1043ad20-8a1f-11e8-8650-492266d3b474.png)

For those using 3rd party proxy switching tool, e.g., Proxy SwitchySharp or or SwitchyOmega, please uncheck "Manage System Proxy" to stop Lantern from alerting.

![image](https://user-images.githubusercontent.com/22091642/44437559-984df980-a56f-11e8-84cf-6e6e5d96d28f.png)