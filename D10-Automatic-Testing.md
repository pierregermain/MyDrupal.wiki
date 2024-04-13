# Debug automatic testing

```
  /**
   * Debug content to web/sites/default/files/debug.html.
   * chmod 777 that file before using this function
   */
  function debugToFile(){
    $meta = "<meta http-equiv='refresh' content='3' >";
    $page = $this->getCurrentPageContent();
    $content = preg_replace('/(<html[^>]*>)/', '$1' . $meta, $page);

    $file_path = '/var/www/html/web/sites/default/files/debug.html';


    // Open the file for writing.
    $file = fopen($file_path, 'w');

    // Check if the file was opened successfully.
    if ($file) {
      // Write content to the file.
      fwrite($file, $content);

      // Close the file handle.
      fclose($file);

      // Return TRUE indicating success.
      return TRUE;
    } else {
      // Return FALSE indicating failure.
      return FALSE;
    }
  }
```