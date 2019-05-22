# Some functions

```
  protected function getFilePath($fid) {

    $file_storage = \Drupal::entityTypeManager()->getStorage('file');
    $file = $file_storage->load($fid);
    $fileUri = $file->getFileUri();
    $filePath = $this->publicFilePath . file_url_transform_relative(file_create_url($fileUri));

    return $filePath;
  }
```