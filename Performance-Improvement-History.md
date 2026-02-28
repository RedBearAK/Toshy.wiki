I'll use this Wiki page to record the performance improvements I've been able to make to the config and the keymapper, instead of continuing to fill up the README with new updates. 

Performance started out really bad on older hardware, and even modern CPUs would have a core or thread saturated by the keymapper attempting to keep up with rapid typing. And there was a frequent "buffering" effect as key events built up in memory and couldn't come out fast enough. (Edit: A cache for repeating input/output has been implemented, early 2026, that helps a lot with the buffering and CPU usage when holding a key down.)

The buffering can still happen on really old CPUs, if the input is fast enough. But the overall performance has improved drastically during the last couple of months. It's worth noting that most of the CPU usage that happens while typing on a really old dual-core system actually appears to be coming from the editor itself, and the shell. The keymapper will only be a relatively small portion of the total CPU usage. 

Using a Python script to estimate the actual equivalent words-per-minute of my "key mashing" testing, it came out to around 225-250 WPM. That's with me literally hitting rolling sequences of keys as fast as I can, and hitting the Space bar frequently to mimic natural word length variation. If you're in the 25-100 WPM typing speed range, the keymapper should currently handle that very well even on most older systems that are still usable in general, and even with the relative complexity of Toshy's config file. If you are using a much simpler "barebones" type of config file, it will have much lower CPU usage than even the best results here. 

## Performance Improvement Updates

### **2026-02-24 UPDATE**: 

By implementing manual "hoisting" or pre-computation of all calls to the `matchProps()` function, storing the resulting returned closures (inner functions) in variables so that only the closure gets called each time the "when" conditional expressions are evaluated (i.e. on every keystroke), a surprising amount of improvement in performance was obtained. 

|------- Machine -------|----------- CPU -----------|-- Before --|--------- After ---------|- Reduction -|
|-----------------------|---------------------------|------------|-------------------------|-------------|
| Acer Aspire 5 Slim    | Ryzen 7 3700U (4C/8T)     | ~1.1%      | ~0.6-0.8%               | ~27-45%     |
| 2012 iMac             | Intel quad-core           | ≤1.8%      | ≤1.1% (often 0.8%)      | ~33%        |
| 2007 White MacBook    | Core 2 Duo (2C/2T)        | ~11-12%    | ~4.0-4.4%               | ~63%        |

As observed in the table, the impact is more significant on slower/older systems with fewer cores or threads. But the CPU usage observed in btop can also vary significantly if the default config throttle delays are changed from 12/18 to something like 6/9. After the drop to 4% on the 2007 MacBook, shortening the throttle delays raised it to about 7.5%. However this is only when doing the rapid typing test (200+ wpm in random key pressing). With normal typing the usage on the 2007 MacBook was more like 1.3%. With a more modern system like my 4c8t Ryzen 3700u laptop, normal typing shows 0.1-0.3% CPU usage with Toshy's complex config, after the addition of hoisted `matchProps()` call ("hmp_*") variables. 

Even `matchProps()` calls using list-of-dicts arguments have been hoisted, which made a big impact. And calls to `matchProps()` that used to be done independently are now hoisted once and then only the closure gets used in conditionals. The process is relatively simple:

```py
###  Hoisted matchProps closures — factory runs once here, not on every key event  ###
hmp_is_remote                   = matchProps(clas=remoteStr)        # Only needed for diagnostic dlg
hmp_not_remote                  = matchProps(not_clas=remoteStr)
hmp_is_terminal                 = matchProps(clas=termStr)
hmp_not_term_or_remote          = matchProps(not_clas=terms_and_remotes_Str)
hmp_not_vscode_or_remote        = matchProps(not_clas=vscodes_and_remotes_Str)
hmp_is_vscode                   = matchProps(clas=vscodeStr)
hmp_numlk_off                   = matchProps(numlk=False)
hmp_is_browser                  = matchProps(clas=browsers_allStr)
hmp_is_chrome_browser           = matchProps(clas=browsers_chromeStr)
hmp_is_firefox_browser          = matchProps(clas=browsers_firefoxStr)
hmp_is_filemanager              = matchProps(clas=filemanagerStr)

# Hoisted list-of-dicts calls — pre-build inner closures at load time
_dialog_escape_closures         = [matchProps(**dct) for dct in dialogs_Escape_lod]
hmp_is_dialog_escape            = lambda ctx: any(c(ctx) for c in _dialog_escape_closures)
_dialog_closewin_closures       = [matchProps(**dct) for dct in dialogs_CloseWin_lod]
hmp_is_dialog_closewin          = lambda ctx: any(c(ctx) for c in _dialog_closewin_closures)
```

Then you just use the hoist variables in the conditionals, instead of directly calling on `matchProps()` over and over, or calling it repeatedly from inside the lambdas:

```py
when = lambda ctx:
    not cnfg.forced_numpad and
    cnfg.screen_has_focus and
    hmp_numlk_off(ctx) and
    hmp_not_kpad_devs(ctx) and
    hmp_not_remote(ctx)
```

This wouldn't be worth the trouble normally with a more limited config file, but in a complex config with many modmaps and keymaps like the Toshy default config, with a few hundred effective calls to `matchProps()` (lists-of-dicts are recursive), it made an obvious difference, especially on low-end systems. 

### **2024-07-25 UPDATE**: 

Measurable improvement in performance again, by removing more resursive lists of conditions and replacing with static regex strings. On a 2007 Core 2 Duo MacBook the maximum CPU usage of the config at high rates of key input was ~10%, while normal typing was around 3%. A 4-core Intel J4125 mini PC now shows ~2%, and a 4c8t Ryzen 3700u laptop shows a forced maximum of ~2.5%, with normal typing using less than 1%. 

### **2024-07-05 UPDATE**: 

Adding to both of the performance updates below, some lists in the config file that are accessed frequently were optimized in a way that once again reduced overall CPU usage while typing. In testing on a multi-core system the CPU usage is usually less than 2%, even while processing keys much faster than most people can type.  

### **2024-06-28 UPDATE**: 

Additional performance (reduction in CPU usage) was gained by rearranging the order of evaluation of multi-condition modmap and keymap conditional expressions in the config file. Conditions that were "lighter" like a simple boolean variable check were placed before conditions that are computationally "heavier", like asking the matching function to evaluate a list of context conditions. This optimization procedure had a surprisingly large effect on how much CPU is used during rapid typing (tested by mashing keys as fast as possible). To get these optimizations of the config file, you will need to grab a new zip file and reinstall Toshy. The improvements from this optimization of the config file conditionals are in addition to the performance improvements described in the earlier update below.  

### **2024-06-15 UPDATE**: 

Some major performance updates to a core property matching function have significantly reduced the CPU usage of Toshy while typing, especially while typing very fast. This should reduce the incidence of seeing a "delay" in characters appearing while typing, which can happen sometimes when a system is experiencing high CPU usage in general. (You can do something like `sudo renice -n -10 $(pgrep xwaykeyz)` if you still have an issue with that, and want the keymapper process to have a higher priority when the system is under heavy load.) There was also a sort of fix inside the keymapper recently to keep repeating keys from using up CPU for no particular benefit. Any new install of Toshy, even from an older zip file, will get that when it clones the keymapper from its GitHub repo. Mostly this will be meaningful in gaming situations where one needs to hold down non-modifier keys, which used to cause the keymapper to use an entire core (or thread) for as long as the key was held down.  
