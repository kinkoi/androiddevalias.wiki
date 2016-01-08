    # Use "-d" to target on the attached device only
    # delete app
    alias delmyapp='adb -d shell pm  install -r "/data/local/tmp/com.xyz.android"'
    # clear app data
    alias clearmyappdata='adb -d shell pm clear com.symphony.android'