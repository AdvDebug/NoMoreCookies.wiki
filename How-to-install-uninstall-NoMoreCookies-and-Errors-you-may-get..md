installing NoMoreCookies is really simple, altho you may get some errors but i will tell you how to fix all of them.

# explaining options

![installation_img](https://github.com/AdvDebug/NoMoreCookies/raw/main/NoMoreCookiesInstaller.PNG?raw=true)

as you can see in the picture, you get an option to both install and uninstall the software.

the option number 1 only hooks non-signed and non-services processes in your system which protects you from stealers that doesn't use process injection (injecting into a signed process) or anything like that and just steals the passwords in the same process it spawned in, and it doesn't have any anti-tamper or anti-unhooking measures which means that it can easily get bypassed but it provides the most stable and fast experience.

the option number 2 also only hooks non-signed and non-services processes but it provides anti-tamper and anti-unhooking protection but as the option number 1 it doesn't protect against stealers that uses process injection but it provides a good balance of protection and usability.

the option number 3 hooks signed and non-signed processes (but it still doesn't hook services to avoid any possible BSODs) and it provides anti-tamper and anti-unhooking protection in addition that it also protects against stealers that uses process injection, but note that this option may break some programs in your system.

# Errors and how to solve them

<details>
<summary>i tried installing NoMoreCookies but it said the Service/File already exists, what should i do?</summary>
<p>

> when you get an error like that then you probably installed NoMoreCookies before and tried updating to another version and NoMoreCookies couldn't replace the files by itself. you can simply delete remove NoMoreCookies Service or Remove NoMoreCookies Dll from AppInit_DLLs reg key and then reboot the system then you should be able to delete them then try installing it again and it should work.

</p>
</details>