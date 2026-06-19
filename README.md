# ReArchiver

ReArchiver is a re-archiving tool designed to rebuild existing archives into a single optimized archive using deduplication and preprocessing techniques.

With deduplication, identical data found across multiple files is stored only once during compression while preserving the original files and directory structure. Preprocessing applies file-specific optimization algorithms before compression, allowing significantly higher compression ratios with minimal effort.

One of ReArchiver's key features is its ability to extract and process existing archives such as ZIP, 7z, and RAR files, then recompress them while preserving their original internal structure. When extracted later, the resulting archive recreates the same archive layout and contents as the originals.

The project is currently under development.


<img width="2037" height="773" alt="ReArchiver" src="https://github.com/user-attachments/assets/a49399fe-ff56-47f1-8f27-adb17754c02b" />
