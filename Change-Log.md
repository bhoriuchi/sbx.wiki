* **12/09/2015**
  * added better error handling and timeout for untrusted code returning a promise
  * published **`1.0.9`** to `npm`
* **10/22/2015**
  * modified the code so that require statements can be used normally in the code and sbx will parse them out in order to require them at runtime which is cleaner than using _modules hash to reference them
  * added the lockdown flag in order to remove require statements when present
  * published **`1.0.0`** to `npm`
* **09/28/2015**
  * created project and published **`0.1.0`** to `npm`