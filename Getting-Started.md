# 🚀 Getting Started

## Installation

UUID is distributed via NuGet. You can install it using one of the following methods:

### Package Manager (PM)
```powershell
Install-Package UUID
```

### .NET CLI
```bash
dotnet add package UUID
```

## Basic Usage

### 1. Create a New UUID

```csharp
using UUID;

// Create a new UUID
UUID id = new UUID();

// Get string representation
string idString = id.ToString(); // "550e8400-e29b-41d4-a716-446655440000"
```

### 2. Parse UUID from String

```csharp
// Parse from string
string uuidString = "550e8400-e29b-41d4-a716-446655440000";
UUID parsed = UUID.Parse(uuidString);

// Try parse (safer)
UUID result;
if (UUID.TryParse(uuidString, out result))
{
    // Successfully parsed
}
```

### 3. Convert to/from GUID

```csharp
// From GUID
Guid guid = Guid.NewGuid();
UUID fromGuid = UUID.FromGuid(guid);

// To GUID
Guid toGuid = fromGuid.ToGuid();
```

### 4. Different String Formats

```csharp
UUID id = new UUID();

// Different string representations
string hex = id.ToString();      // Hexadecimal
string base32 = id.ToBase32();   // Base32
string base64 = id.ToBase64();   // Base64
```

### 5. Thread-Safe Operations

```csharp
// Thread-safe UUID generation
Parallel.For(0, 1000, _ => {
    UUID id = new UUID();
    // Use the ID safely across threads
});
```

## Next Steps

- Check out [Detailed Usage](Detailed-Usage) for advanced features
- Review [Performance](Performance) for optimization tips
- See [Examples](Examples) for more code samples
- Refer to [API Reference](API-Reference) for complete documentation

## Common Issues and Solutions

1. **Performance in High-Load Scenarios**
   - Use the built-in thread-safe generation
   - Consider bulk generation for batch operations

2. **String Format Compatibility**
   - Use appropriate string format methods based on your needs
   - Consider using Base32 for URL-safe strings

3. **Memory Usage**
   - UUID struct is optimized for minimal memory footprint
   - Use array pooling for bulk operations