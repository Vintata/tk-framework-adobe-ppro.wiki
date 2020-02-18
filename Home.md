# WARNING

Check current **tk-core** version! It must be at least **0.18.164**

# How to make Premiere enabled framework from fresh tk-framework-adobe

1. Get original sources of **tk-framework-adobe** and [apply some minor changes](#enable-premiere).

1. Generate [code-signing certificate](#generate-certificate).

1. [Build and sign](#build-and-sign) **com.sg.basic.adobe.zxp** file.

1. Use patched **tk-framework-adobe** as an [alternative framework](#alternative-framework) for Shotgun.

[Additional info](#additional-info)

# <a name="enable-premiere"/>How to enable Premiere Pro CC

1. Clone https://github.com/shotgunsoftware/tk-framework-adobe and rename it to **tk-framework-adobe-ppro**.

1. Open **cep/.debug** and add:

    `<Host Name="PPRO" Port="45219"/>` to `<Extension Id="com.sg.basic.adobe.panel"><HostList>`

    `<Host Name="PPRO" Port="45229"/>` to `<Extension Id="com.sg.basic.adobe.manager"><HostList>`

1. Open **CSXS/manifest.xml** and add:

    `<Host Name="PPRO" Version="11.0"/>` to `<ExecutionEnvironment><HostList>`

1. Open **js/shotgun/constants.js** and insert the following into `sh_constants.product_info = {`

```javascript
    // Premiere
    PPRO: {
        display_name: "Premiere",
        tk_engine_name: "tk-premiere",
        debug_url: "http://localhost:45219"
```

1. Open **js/shotgun/manager.js** and replace `const _app_is_supported = function() {` with:

```javascript
    const _app_is_supported = function() {
	return true;
    }
```
1. Open **js/shotgun/panel.js** and insert the following into `const _make_persistent = function(persistent) {`

```javascript
    const _make_persistent = function(persistent) {

        // Premiere Pro has its own way to specify persistence
        if (_cs_interface.getApplicationID() == "PPRO") {
            _cs_interface.evalScript(
                "app.setExtensionPersistent('"
                + _cs_interface.getExtensionID()
                + "',"
                + (persistent ? 1 : 0)
                + ")",
              function(){}
            );
            return true;
        }
```

**Warning**: Don't break the syntax of javascript.

# <a name="generate-certificate"/>How to generate code-signing certificate

1. Download `ZXPSignCMD`:

   https://github.com/Adobe-CEP/CEP-Resources/blob/master/ZXPSignCMD/4.0.7/win64/ZXPSignCmd.exe

1. Generate a certificate like this:

   `ZXPSignCmd.exe -selfSignedCert VN HCMC Vintata oleg abc123 vintata_adobe_cert.p12`

   For details, see: https://github.com/Adobe-CEP/Getting-Started-guides/tree/master/Package%20Distribute%20Install

# <a name="build-and-sign"/>How to build and sign **zxp** Adobe extension

1. Go to **tk-framework-adobe-ppro/dev**.

1. Open **env.cmd** and specify actual values/paths for:

    `TK_CORE_VERSION=0.18.167`

    `ZXP_SIGN_TOOL=X:/path/to/ZXPSignCmd.exe`

    `CERTIFICATE_FILE=X:/path/to/vintata_adobe_cert.p12`

    `CERTIFICATE_PASS=abc123`

1. Open **build_extension.py** and replace invalid `TIMESTAMP_URL` with:

    ```python
    TIMESTAMP_URL = "http://time.certum.pl"
    ```
1. Run `make sign`

# <a name="alternative-framework"/>How to upload to Shotgun

unfinished

# <a name="additional-info"/>How to verify validity of signed zxp

`ZXPSignCmd -verify com.sg.basic.adobe.zxp -certinfo`

# How to examine which tk-framework-adobe is used

1. Go to **%APPDATA%/Roaming/Adobe/CEP/extensions/com.sg.basic.adobe/CSXS/**

1. Open **manifest.xml**

1. Check presence of `<Host Name="PPRO" Version="11.0"/>`

1. Delete **%APPDATA%/Roaming/Adobe/CEP/extensions/com.sg.basic.adobe/** if necessary and restart _Adobe Premiere Pro CC_.

# How to change logging level

1. Run `regedit.exe`

2. Add the following keys (if none):

    `Computer\HKEY_CURRENT_USER\Software\Adobe\CSXS.6`

    `Computer\HKEY_CURRENT_USER\Software\Adobe\CSXS.7`

    `Computer\HKEY_CURRENT_USER\Software\Adobe\CSXS.8`

3. Insert `LogLevel 6` into each key above.

# How to use com.sg.basic.adobe.zxp without code-signing

**WARNING**: Only for testing.

Insert `PlayerDebugMode 1` into each key above.

