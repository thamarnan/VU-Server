# VU-Server Fix: VuDial Black Screen After Failed Image Update

Patch for [SasaKaranovic/VU-Server](https://github.com/SasaKaranovic/VU-Server).
Prevents the Streacom VuDial e-ink display from going black when a serial image transfer fails.

## Problem

When `update_display()` clears the dial buffer and a serial timeout occurs mid-transfer,
the old code still called `dial_display_show()`, committing an empty buffer to the e-ink.

## Files to change

| File | What changes |
|------|--------------|
| `dial_driver.py` | Validate image before clear; return `False` on failure; skip show |
| `server_dial_handler.py` | `_resolve_image_path()` helper; retry on failure; store absolute paths |
| `server.py` | `force=true` query param actually works |

## Apply & verify

```bash
# 1. Apply patches to the three files
# 2. Restart
sudo systemctl restart vu-server.service

# 3. Re-push affected dial image
curl -F "imgfile=@upload/img_<DIAL_UID>" \
  "http://localhost:5340/api/v0/dial/<DIAL_UID>/image/set?key=<API_KEY>&force=true"
```

<style>
  .diff-file { margin: 1.5rem 0 2.5rem; border: 1px solid #d0d7de; border-radius: 8px; overflow: hidden; }
  .diff-file h3 { margin: 0; padding: 12px 16px; background: #f6f8fa; border-bottom: 1px solid #d0d7de; font-size: 1rem; }
  .diff-code { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12px; line-height: 1.45; overflow-x: auto; }
  .diff-meta { color: #656d76; background: #f6f8fa; padding: 0 16px; white-space: pre; }
  .diff-hunk { color: #0550ae; background: #ddf4ff; padding: 0 16px; font-weight: 600; white-space: pre; }
  .diff-add { color: #116329; background: #dafbe1; padding: 0 16px; white-space: pre; }
  .diff-del { color: #82071e; background: #ffebe9; padding: 0 16px; white-space: pre; }
  .diff-ctx { color: #1f2328; background: #ffffff; padding: 0 16px; white-space: pre; }
</style>

---

## `dial_driver.py`

Pre-validate image before clearing display; skip show on transfer failure

<details>
<summary><strong>Unified diff</strong> (click to expand)</summary>

```diff
--- a/dial_driver.py
+++ b/dial_driver.py
@@ -358,11 +358,18 @@
             return False
 
         img_data = self.img_to_binary(img_filepath, True)
+        if not img_data:
+            logger.error(f"File '{img_filepath}' produced no image data.")
+            return False
         return self.display_send_image_data(device, img_data)
 
     def display_send_image_data(self, device, imageData):
         logger.debug(f"@display_send_image_data(device={device}, imageData={imageData})")
         device = self._verify_device(device)
+
+        if not imageData:
+            logger.error("Empty image data, aborting display update.")
+            return False
 
         # chunkSize = self._get_max_packet_size()
         chunkSize = 1000 # 1000 bytes at a time
@@ -455,16 +462,27 @@
         logger.debug(f"@update_display(device={device})")
         device = self._verify_device(device)
 
+        if imageData is None and imageFile is not None:
+            if not os.path.exists(imageFile):
+                logger.error(f"Image file '{imageFile}' does not exist, aborting display update.")
+                return False
+            imageData = self.img_to_binary(imageFile, True)
+            if not imageData:
+                logger.error(f"Image file '{imageFile}' produced no image data, aborting display update.")
+                return False
+        elif imageData is None:
+            raise ValueError("Image data and ImageFile can't both be none!")
+
         self.dial_display_clear(device, True)
         self.dial_display_goto_xy(device, 0, 0)
 
-        if imageData is not None:
-            self.display_send_image_data(device, imageData)
-        elif imageFile is not None:
-            self.display_send_image(device, imageFile)
-        else:
-            raise ValueError("Image data and ImageFile can't both be none!")
-        self.dial_display_show(device)
+        if not self.display_send_image_data(device, imageData):
+            logger.error(f"Image transfer failed for device {device}; skipping show to avoid blank screen.")
+            return False
+
+        if not self.dial_display_show(device):
+            logger.error(f"Failed to show image on device {device}.")
+            return False
         return True
```

</details>

<div class="diff-file">
<h3>HTML diff — dial_driver.py</h3>
<div class="diff-code"><div class="diff-meta">--- a/dial_driver.py</div>
<div class="diff-meta">+++ b/dial_driver.py</div>
<div class="diff-hunk">@@ -358,11 +358,18 @@</div>
<div class="diff-ctx">             return False</div>
<div class="diff-ctx"> </div>
<div class="diff-ctx">         img_data = self.img_to_binary(img_filepath, True)</div>
<div class="diff-add">+        if not img_data:</div>
<div class="diff-add">+            logger.error(f&quot;File &#x27;{img_filepath}&#x27; produced no image data.&quot;)</div>
<div class="diff-add">+            return False</div>
<div class="diff-ctx">         return self.display_send_image_data(device, img_data)</div>
<div class="diff-ctx"> </div>
<div class="diff-ctx">     def display_send_image_data(self, device, imageData):</div>
<div class="diff-ctx">         logger.debug(f&quot;@display_send_image_data(device={device}, imageData={imageData})&quot;)</div>
<div class="diff-ctx">         device = self._verify_device(device)</div>
<div class="diff-add">+</div>
<div class="diff-add">+        if not imageData:</div>
<div class="diff-add">+            logger.error(&quot;Empty image data, aborting display update.&quot;)</div>
<div class="diff-add">+            return False</div>
<div class="diff-ctx"> </div>
<div class="diff-ctx">         # chunkSize = self._get_max_packet_size()</div>
<div class="diff-ctx">         chunkSize = 1000 # 1000 bytes at a time</div>
<div class="diff-hunk">@@ -455,16 +462,27 @@</div>
<div class="diff-ctx">         logger.debug(f&quot;@update_display(device={device})&quot;)</div>
<div class="diff-ctx">         device = self._verify_device(device)</div>
<div class="diff-ctx"> </div>
<div class="diff-add">+        if imageData is None and imageFile is not None:</div>
<div class="diff-add">+            if not os.path.exists(imageFile):</div>
<div class="diff-add">+                logger.error(f&quot;Image file &#x27;{imageFile}&#x27; does not exist, aborting display update.&quot;)</div>
<div class="diff-add">+                return False</div>
<div class="diff-add">+            imageData = self.img_to_binary(imageFile, True)</div>
<div class="diff-add">+            if not imageData:</div>
<div class="diff-add">+                logger.error(f&quot;Image file &#x27;{imageFile}&#x27; produced no image data, aborting display update.&quot;)</div>
<div class="diff-add">+                return False</div>
<div class="diff-add">+        elif imageData is None:</div>
<div class="diff-add">+            raise ValueError(&quot;Image data and ImageFile can&#x27;t both be none!&quot;)</div>
<div class="diff-add">+</div>
<div class="diff-ctx">         self.dial_display_clear(device, True)</div>
<div class="diff-ctx">         self.dial_display_goto_xy(device, 0, 0)</div>
<div class="diff-ctx"> </div>
<div class="diff-del">-        if imageData is not None:</div>
<div class="diff-del">-            self.display_send_image_data(device, imageData)</div>
<div class="diff-del">-        elif imageFile is not None:</div>
<div class="diff-del">-            self.display_send_image(device, imageFile)</div>
<div class="diff-del">-        else:</div>
<div class="diff-del">-            raise ValueError(&quot;Image data and ImageFile can&#x27;t both be none!&quot;)</div>
<div class="diff-del">-        self.dial_display_show(device)</div>
<div class="diff-add">+        if not self.display_send_image_data(device, imageData):</div>
<div class="diff-add">+            logger.error(f&quot;Image transfer failed for device {device}; skipping show to avoid blank screen.&quot;)</div>
<div class="diff-add">+            return False</div>
<div class="diff-add">+</div>
<div class="diff-add">+        if not self.dial_display_show(device):</div>
<div class="diff-add">+            logger.error(f&quot;Failed to show image on device {device}.&quot;)</div>
<div class="diff-add">+            return False</div>
<div class="diff-ctx">         return True</div></div>
</div>

---

## `server_dial_handler.py`

Resolve image paths to absolute upload/ paths; retry failed updates

<details>
<summary><strong>Unified diff</strong> (click to expand)</summary>

```diff
--- a/server_dial_handler.py
+++ b/server_dial_handler.py
@@ -19,6 +19,7 @@
     def __init__(self, dial_driver, server_config):
         self.dial_driver = dial_driver
         self.server_config = server_config
+        self.upload_dir = os.path.join(os.path.dirname(os.path.realpath(__file__)), 'upload')
 
         # Communication timeout
         cfg = self.server_config.get_server_config()
@@ -101,13 +102,29 @@
             self.dial_set_easing_dial(dial['uid'], step=dial_step, period=dial_period)
             self.dial_set_easing_backlight(dial['uid'], step=backlight_step, period=backlight_period)
 
+    def _resolve_image_path(self, image_file):
+        if os.path.isabs(image_file) and os.path.exists(image_file):
+            return image_file
+
+        filepath = os.path.join(self.upload_dir, image_file)
+        if os.path.exists(filepath):
+            return filepath
+
+        blank = os.path.join(self.upload_dir, 'img_blank')
+        if os.path.exists(blank):
+            logger.warning(f"Image '{image_file}' not found, falling back to blank image.")
+            return blank
+
+        logger.error(f"Image '{image_file}' not found and no blank fallback exists.")
+        return None
+
     def _check_upload_for_dial_image(self, dial_uid):
         filename = f'img_{dial_uid}'
-        filepath = os.path.join(os.path.dirname(os.path.realpath(__file__)), 'upload', filename)
+        filepath = os.path.join(self.upload_dir, filename)
         if os.path.exists(filepath):
-            return filename
-
-        return 'img_blank'
+            return filepath
+
+        return os.path.join(self.upload_dir, 'img_blank')
 
     # TODO: Update to send multiple/all dial values in one go instead one-by-one
     def _periodic_update_dial_values(self):
@@ -143,11 +160,18 @@
         updated = 0
         for _, dial in self.dials.items():
             if dial['image_changed']:
-                logger.debug("Updating images")
-                self.dial_driver.update_display(device=dial['index'], imageFile=dial['image_file'])
-                dial['update_deadline'] = time() + self.communication_timeout
-                dial['image_changed'] = False
-                updated = updated+1
+                image_path = self._resolve_image_path(dial['image_file'])
+                if image_path is None:
+                    logger.error(f"Skipping image update for dial {dial['uid']}: image file not found.")
+                    continue
+
+                logger.debug(f"Updating image for dial {dial['uid']} from {image_path}")
+                if self.dial_driver.update_display(device=dial['index'], imageFile=image_path):
+                    dial['update_deadline'] = time() + self.communication_timeout
+                    dial['image_changed'] = False
+                    updated = updated+1
+                else:
+                    logger.error(f"Image update failed for dial {dial['uid']}, will retry.")
         return updated
 
     def _periodic_keep_alive(self):
@@ -276,8 +300,13 @@
             logger.error(f"Dial {dial_uid} does not exist in dial list.")
             return False
 
-        logger.debug(f"Queueing dial {dial_uid} background image to {image_file}")
-        self.dials[dial_uid]['image_file'] = image_file
+        image_path = self._resolve_image_path(image_file)
+        if image_path is None:
+            logger.error(f"Dial {dial_uid} image file '{image_file}' does not exist.")
+            return False
+
+        logger.debug(f"Queueing dial {dial_uid} background image to {image_path}")
+        self.dials[dial_uid]['image_file'] = image_path
         self.dials[dial_uid]['image_changed'] = True
         return True
```

</details>

<div class="diff-file">
<h3>HTML diff — server_dial_handler.py</h3>
<div class="diff-code"><div class="diff-meta">--- a/server_dial_handler.py</div>
<div class="diff-meta">+++ b/server_dial_handler.py</div>
<div class="diff-hunk">@@ -19,6 +19,7 @@</div>
<div class="diff-ctx">     def __init__(self, dial_driver, server_config):</div>
<div class="diff-ctx">         self.dial_driver = dial_driver</div>
<div class="diff-ctx">         self.server_config = server_config</div>
<div class="diff-add">+        self.upload_dir = os.path.join(os.path.dirname(os.path.realpath(__file__)), &#x27;upload&#x27;)</div>
<div class="diff-ctx"> </div>
<div class="diff-ctx">         # Communication timeout</div>
<div class="diff-ctx">         cfg = self.server_config.get_server_config()</div>
<div class="diff-hunk">@@ -101,13 +102,29 @@</div>
<div class="diff-ctx">             self.dial_set_easing_dial(dial[&#x27;uid&#x27;], step=dial_step, period=dial_period)</div>
<div class="diff-ctx">             self.dial_set_easing_backlight(dial[&#x27;uid&#x27;], step=backlight_step, period=backlight_period)</div>
<div class="diff-ctx"> </div>
<div class="diff-add">+    def _resolve_image_path(self, image_file):</div>
<div class="diff-add">+        if os.path.isabs(image_file) and os.path.exists(image_file):</div>
<div class="diff-add">+            return image_file</div>
<div class="diff-add">+</div>
<div class="diff-add">+        filepath = os.path.join(self.upload_dir, image_file)</div>
<div class="diff-add">+        if os.path.exists(filepath):</div>
<div class="diff-add">+            return filepath</div>
<div class="diff-add">+</div>
<div class="diff-add">+        blank = os.path.join(self.upload_dir, &#x27;img_blank&#x27;)</div>
<div class="diff-add">+        if os.path.exists(blank):</div>
<div class="diff-add">+            logger.warning(f&quot;Image &#x27;{image_file}&#x27; not found, falling back to blank image.&quot;)</div>
<div class="diff-add">+            return blank</div>
<div class="diff-add">+</div>
<div class="diff-add">+        logger.error(f&quot;Image &#x27;{image_file}&#x27; not found and no blank fallback exists.&quot;)</div>
<div class="diff-add">+        return None</div>
<div class="diff-add">+</div>
<div class="diff-ctx">     def _check_upload_for_dial_image(self, dial_uid):</div>
<div class="diff-ctx">         filename = f&#x27;img_{dial_uid}&#x27;</div>
<div class="diff-del">-        filepath = os.path.join(os.path.dirname(os.path.realpath(__file__)), &#x27;upload&#x27;, filename)</div>
<div class="diff-add">+        filepath = os.path.join(self.upload_dir, filename)</div>
<div class="diff-ctx">         if os.path.exists(filepath):</div>
<div class="diff-del">-            return filename</div>
<div class="diff-del">-</div>
<div class="diff-del">-        return &#x27;img_blank&#x27;</div>
<div class="diff-add">+            return filepath</div>
<div class="diff-add">+</div>
<div class="diff-add">+        return os.path.join(self.upload_dir, &#x27;img_blank&#x27;)</div>
<div class="diff-ctx"> </div>
<div class="diff-ctx">     # TODO: Update to send multiple/all dial values in one go instead one-by-one</div>
<div class="diff-ctx">     def _periodic_update_dial_values(self):</div>
<div class="diff-hunk">@@ -143,11 +160,18 @@</div>
<div class="diff-ctx">         updated = 0</div>
<div class="diff-ctx">         for _, dial in self.dials.items():</div>
<div class="diff-ctx">             if dial[&#x27;image_changed&#x27;]:</div>
<div class="diff-del">-                logger.debug(&quot;Updating images&quot;)</div>
<div class="diff-del">-                self.dial_driver.update_display(device=dial[&#x27;index&#x27;], imageFile=dial[&#x27;image_file&#x27;])</div>
<div class="diff-del">-                dial[&#x27;update_deadline&#x27;] = time() + self.communication_timeout</div>
<div class="diff-del">-                dial[&#x27;image_changed&#x27;] = False</div>
<div class="diff-del">-                updated = updated+1</div>
<div class="diff-add">+                image_path = self._resolve_image_path(dial[&#x27;image_file&#x27;])</div>
<div class="diff-add">+                if image_path is None:</div>
<div class="diff-add">+                    logger.error(f&quot;Skipping image update for dial {dial[&#x27;uid&#x27;]}: image file not found.&quot;)</div>
<div class="diff-add">+                    continue</div>
<div class="diff-add">+</div>
<div class="diff-add">+                logger.debug(f&quot;Updating image for dial {dial[&#x27;uid&#x27;]} from {image_path}&quot;)</div>
<div class="diff-add">+                if self.dial_driver.update_display(device=dial[&#x27;index&#x27;], imageFile=image_path):</div>
<div class="diff-add">+                    dial[&#x27;update_deadline&#x27;] = time() + self.communication_timeout</div>
<div class="diff-add">+                    dial[&#x27;image_changed&#x27;] = False</div>
<div class="diff-add">+                    updated = updated+1</div>
<div class="diff-add">+                else:</div>
<div class="diff-add">+                    logger.error(f&quot;Image update failed for dial {dial[&#x27;uid&#x27;]}, will retry.&quot;)</div>
<div class="diff-ctx">         return updated</div>
<div class="diff-ctx"> </div>
<div class="diff-ctx">     def _periodic_keep_alive(self):</div>
<div class="diff-hunk">@@ -276,8 +300,13 @@</div>
<div class="diff-ctx">             logger.error(f&quot;Dial {dial_uid} does not exist in dial list.&quot;)</div>
<div class="diff-ctx">             return False</div>
<div class="diff-ctx"> </div>
<div class="diff-del">-        logger.debug(f&quot;Queueing dial {dial_uid} background image to {image_file}&quot;)</div>
<div class="diff-del">-        self.dials[dial_uid][&#x27;image_file&#x27;] = image_file</div>
<div class="diff-add">+        image_path = self._resolve_image_path(image_file)</div>
<div class="diff-add">+        if image_path is None:</div>
<div class="diff-add">+            logger.error(f&quot;Dial {dial_uid} image file &#x27;{image_file}&#x27; does not exist.&quot;)</div>
<div class="diff-add">+            return False</div>
<div class="diff-add">+</div>
<div class="diff-add">+        logger.debug(f&quot;Queueing dial {dial_uid} background image to {image_path}&quot;)</div>
<div class="diff-add">+        self.dials[dial_uid][&#x27;image_file&#x27;] = image_path</div>
<div class="diff-ctx">         self.dials[dial_uid][&#x27;image_changed&#x27;] = True</div>
<div class="diff-ctx">         return True</div></div>
</div>

---

## `server.py`

Fix force=true query parameter

<details>
<summary><strong>Unified diff</strong> (click to expand)</summary>

```diff
--- a/server.py
+++ b/server.py
@@ -152,7 +152,7 @@
     def post(self, dial_uid):
         get_force = self.get_argument('force', False)
 
-        force_img_update = bool(get_force is True)
+        force_img_update = str(get_force).lower() in ('true', '1', 'yes')
 
         logger.debug(f"Request:SET_IMAGE - Device:{dial_uid}")
```

</details>

<div class="diff-file">
<h3>HTML diff — server.py</h3>
<div class="diff-code"><div class="diff-meta">--- a/server.py</div>
<div class="diff-meta">+++ b/server.py</div>
<div class="diff-hunk">@@ -152,7 +152,7 @@</div>
<div class="diff-ctx">     def post(self, dial_uid):</div>
<div class="diff-ctx">         get_force = self.get_argument(&#x27;force&#x27;, False)</div>
<div class="diff-ctx"> </div>
<div class="diff-del">-        force_img_update = bool(get_force is True)</div>
<div class="diff-add">+        force_img_update = str(get_force).lower() in (&#x27;true&#x27;, &#x27;1&#x27;, &#x27;yes&#x27;)</div>
<div class="diff-ctx"> </div>
<div class="diff-ctx">         logger.debug(f&quot;Request:SET_IMAGE - Device:{dial_uid}&quot;)</div></div>
</div>
