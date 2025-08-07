# File Management Commands

File organisation, batch operations, and intelligent file management tools.

## Purpose

This directory contains commands for efficient file and directory management, including batch operations, organisation tools, and intelligent file processing workflows.

## Available Commands

### File Organisation
- **`organise-by-type.yaml`** - Organise files by type into appropriate folders
- **`organise-by-date.yaml`** - Organise files chronologically by creation/modification date
- **`duplicate-find.yaml`** - Find and manage duplicate files
- **`cleanup-downloads.yaml`** - Clean and organise Downloads folder

### Batch Operations
- **`batch-rename.yaml`** - Rename multiple files with intelligent patterns
- **`batch-convert.yaml`** - Convert files between formats in batches
- **`batch-resize.yaml`** - Resize images in batch with quality options
- **`batch-compress.yaml`** - Compress files and folders efficiently

### File Analysis
- **`file-analyse.yaml`** - Analyse file types, sizes, and metadata
- **`large-files.yaml`** - Find large files consuming disk space
- **`old-files.yaml`** - Find old files for archival or deletion
- **`broken-links.yaml`** - Find and fix broken symbolic links

### Archive Management
- **`archive-create.yaml`** - Create archives with optimal compression
- **`archive-extract.yaml`** - Extract archives safely with validation
- **`archive-convert.yaml`** - Convert between archive formats
- **`archive-test.yaml`** - Test archive integrity

### Synchronisation
- **`sync-folders.yaml`** - Synchronise folders with conflict resolution
- **`backup-incremental.yaml`** - Create incremental backups
- **`mirror-directory.yaml`** - Mirror directory structures
- **`cloud-sync.yaml`** - Synchronise with cloud storage services

### Security & Privacy
- **`secure-delete.yaml`** - Securely delete sensitive files
- **`encrypt-files.yaml`** - Encrypt files and folders
- **`permission-fix.yaml`** - Fix file and folder permissions
- **`metadata-strip.yaml`** - Strip metadata from files for privacy

### Search & Filter
- **`smart-search.yaml`** - Intelligent file searching with filters
- **`content-search.yaml`** - Search file contents across multiple formats
- **`regex-filter.yaml`** - Filter files using regular expressions
- **`tag-manage.yaml`** - Manage file tags and labels (macOS)

### Media Management
- **`media-organise.yaml`** - Organise photos and videos by date/location
- **`media-convert.yaml`** - Convert media files between formats
- **`exif-manage.yaml`** - Manage EXIF data in photos
- **`playlist-create.yaml`** - Create playlists from music files

### Development Files
- **`code-organise.yaml`** - Organise code files and projects
- **`temp-cleanup.yaml`** - Clean temporary and build files
- **`config-backup.yaml`** - Backup configuration files
- **`dotfiles-manage.yaml`** - Manage dotfiles and configurations

## Best Practices

- Always create backups before destructive operations
- Provide progress indicators for long-running operations
- Support undo operations where possible
- Respect file system permissions and ownership

## Safety Features

- Automatic backup creation before major changes
- Confirmation prompts for destructive operations
- Dry-run mode for testing operations
- Detailed operation logging

## File Format Support

Commands support common formats:
- Images (JPEG, PNG, TIFF, HEIC, etc.)
- Documents (PDF, DOC, TXT, Markdown, etc.)
- Archives (ZIP, TAR, 7Z, RAR, etc.)
- Media (MP4, AVI, MP3, FLAC, etc.)
- Code files (all major programming languages)

## Integration

These commands integrate with:
- macOS Finder and file system
- Cloud storage services (iCloud, Dropbox, etc.)
- Image and media processing tools
- Version control systems

---

*File management commands are designed to automate tedious file operations while maintaining data safety and organisation.*
