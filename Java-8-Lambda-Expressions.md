```
FileFilter fileFilter = new FileFilter() {
      @Override
      public boolean accept(File file) {
        return file.getName().endsWith("java");
      }
}
```
translates to the following Java 8 Lambda expression:

```
FileFilter fileFilter = (File file) -> file.getName().endsWith("java");
```