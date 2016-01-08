    # Use "-d" to target on the attached device only
    alias delmyapp='adb -d shell pm  install -r "/data/local/tmp/com.xyz.android"'
    alias clearmyappdata='adb -d shell pm clear com.symphony.android'