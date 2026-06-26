# HP Prodesk-G3600-SFF OC EFI Files
Some EFI files for Hp Prodesk G3 600 SFF Desktop. Running on MacOS Tahoe 26.5.1. Works stable enough for daily browsing, light gaming, media playback and work. Daily driving myself for more than 1 month.
I actually intended to only run sequeoia on it. However MacOS auto updated to tahoe one night(should have turned off auto updates.) and it ran without many problems. So you can use these EFI files for sequeioa too.

![](Desktop.png)
### What's working currently?
***
- ACPI power management working stablely 
- Facetime works and logitech cameras work with logitune app.
- Bluetooth works but can crash periodically(restart to fix). This is also present in sequeioa.
- Audio works beautifully in Sequeioa. However AppleHDA.kext is no longer present in macOS 26, resulting in AppleALC not working. So internal speakers do not work in Tahoe. However I used VoodooHDA.text and we get front headphone jack and rear audio jacks working, but internal speakers do not work. But any other devices like HDMI/USB audio devices/Bluetooth devices work.
- No stablility issues and boot issues.
- Ethernet port should work(Haven't check). 
- using itwlm and heliport.app we can use internal intel wifi which shows up as ethernet. You could use airportitlwm but heliport works fine.
- You can control brightness using monitor control.
### What doesn't work?
___
- iMessages does not work.
- Sleep also does not work(Kaby lake issues). Another thing that if the display does sleep due to idling, you have to reconnect the adapter to start the display.
- Front USB C port.
- I have disabled some rear USB ports. However if one wants, they can enable them through [corpnewt/USBMap](https://github.com/corpnewt/USBMap).

### Hardware info
---
| Component | Model| 
|----------|----------|
| Name | HP Prodesk G3-600 SFF
|GPU| Intel HD Graphics 630
| CPU | Intel i5-7500 @3.4GHz
|SSD |Crucial BX500 240GB
|Network| Using heliport
|Ethernet|Intel I219LM5 PCI Express Gigabit Ethernet
|Bluetooth|Internal Intel bluetooth
___
I wanting to fix the other issues and make this a perfect hackintosh as the sunset shines from the golden gate on hackintoshes. I will also rice this os using a tiling manager and a waybar like app. Feel free to raise any issues and hope you can also contribute. 

I don't think anyone will use this, but random person who is hackintoshing their desktop after many years, hii and hope you can star this repo.