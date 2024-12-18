# 📝 Changelog

All notable changes to the UUID library will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.5] - 2024-12-18

### Added
- Added serialization support through two new packages:
  - `UUID.Serialization.System` for System.Text.Json
  - `UUID.Serialization.Newtonsoft` for Newtonsoft.Json
- Added comprehensive serialization documentation
- Added benchmark projects for serialization performance testing
- Added serialization examples in wiki and documentation

### Changed
- Updated project structure to include serialization packages
- Enhanced documentation with serialization guidelines

## [1.0.2] - 2024-12-18

### Added
- Initial release of UUID library
- Basic UUID generation functionality
- Thread-safe operations
- GUID compatibility
- String format support (Hex, Base32, Base64)
- Comprehensive unit tests
- Performance benchmarks
- Enhanced documentation with detailed examples
- Improved thread safety documentation
- Added performance benchmarking guidelines

### Changed
- Minimum .NET SDK requirement set to 9.0
- Development environment requirements updated
- Updated wiki documentation to English
- Improved code examples in documentation
- Enhanced API reference documentation

### Fixed
- Documentation formatting and consistency
- Code sample syntax highlighting
- Wiki page cross-references

### Security
- Cryptographically secure random number generation
- Thread-safe implementation
- Secure string parsing

## Breaking Changes

### Version 1.0.2
- Projects require .NET SDK 9.0 or newer
- Visual Studio 2022 or newer required for development

## Deprecation Notices

Currently, there are no deprecated features or APIs.

## Future Plans

- Additional string format support
- Enhanced performance optimizations
- Extended platform support
- Additional utility methods

## Reporting Issues

If you encounter any issues or have suggestions:
1. Check the [existing issues](https://github.com/Taiizor/UUID/issues)
2. Create a new issue with detailed information
3. Follow the issue template guidelines