# Troubleshooting

Comprehensive troubleshooting guide for Qiling Framework covering common issues, error messages, and solutions for production environments.

## Quick Diagnosis

### Instant Issue Resolution

**Check Your Setup:**
```bash
# Verify Qiling installation
python -c "import qiling; print(qiling.__version__)"

# Check Python version (requires 3.8+)
python --version

# Verify dependencies
pip list | grep -E "(unicorn|capstone|keystone)"

# Test basic functionality
qltool --help
```

**Common Quick Fixes:**
```bash
# Update Qiling to latest version
pip install --upgrade qiling

# Reinstall with dependencies
pip uninstall qiling unicorn capstone keystone-engine
pip install qiling

# Clear Python cache
find . -name "*.pyc" -delete
find . -name "__pycache__" -delete
```

## Installation Issues

### Python Version Compatibility

**Error:** `Qiling requires Python 3.8 or higher`
```bash
# Check Python version
python --version
python3 --version

# Install correct Python version (Ubuntu/Debian)
sudo apt update
sudo apt install python3.11 python3.11-venv python3.11-dev

# Create virtual environment with correct version
python3.11 -m venv qiling-env
source qiling-env/bin/activate
pip install qiling
```

**Error:** `ModuleNotFoundError: No module named 'qiling'`
```bash
# Check if you're in the correct virtual environment
which python
which pip

# Verify installation location
pip show qiling

# Reinstall in current environment
pip install --force-reinstall qiling
```

### Dependency Issues

**Unicorn Engine Installation Failure:**
```bash
# macOS with Homebrew
brew install cmake
pip install unicorn

# Ubuntu/Debian
sudo apt install build-essential cmake
pip install unicorn

# From source (if pip fails)
git clone https://github.com/unicorn-engine/unicorn.git
cd unicorn
./make.sh
cd bindings/python
python setup.py install
```

**Keystone Engine Issues on macOS:**
```bash
# Install from source to avoid i386 architecture issues
git clone https://github.com/keystone-engine/keystone
cd keystone
mkdir build && cd build
../make-share.sh
cd ../bindings/python
sudo make install
```

**Capstone Engine Problems:**
```bash
# Reinstall capstone
pip uninstall capstone
pip install --no-cache-dir capstone

# Install from source if needed
git clone https://github.com/capstone-engine/capstone.git
cd capstone
./make.sh
cd bindings/python
python setup.py install
```

## Runtime Errors

### Memory and Loading Issues

**Error:** `QlErrorFileNotFound: [Errno 2] No such file or directory`
```python
# Check file paths and permissions
import os
from qiling import Qiling

def diagnose_file_issue(binary_path, rootfs_path):
    # Check binary exists
    if not os.path.exists(binary_path):
        print(f"Binary not found: {binary_path}")
        return False
    
    # Check rootfs exists
    if not os.path.exists(rootfs_path):
        print(f"Rootfs not found: {rootfs_path}")
        return False
    
    # Check permissions
    if not os.access(binary_path, os.R_OK):
        print(f"No read permission for: {binary_path}")
        return False
    
    print("File paths and permissions OK")
    return True

# Usage
diagnose_file_issue("/path/to/binary", "/path/to/rootfs")
```

**Error:** `QlMemoryMappedError: Memory mapping failed`
```python
def fix_memory_mapping_issue(ql):
    """Common memory mapping fixes"""
    
    # Check available virtual memory space
    import psutil
    memory = psutil.virtual_memory()
    
    if memory.percent > 80:
        print("Warning: High memory usage, consider freeing memory")
    
    # Reduce memory usage
    ql.verbose = QL_VERBOSE.OFF  # Disable verbose output
    
    # Use smaller stack/heap if needed
    # This would need to be set during initialization
    pass

# Alternative: Use memory-constrained mode
from qiling.const import QL_VERBOSE

ql = Qiling([binary_path], rootfs_path, 
           verbose=QL_VERBOSE.OFF,  # Reduce memory overhead
           console=False)  # Disable console output
```

### Architecture Detection Issues

**Error:** `QlErrorArch: Unsupported architecture`
```python
def diagnose_architecture_issue(binary_path):
    """Diagnose architecture detection problems"""
    
    try:
        with open(binary_path, 'rb') as f:
            header = f.read(64)
        
        # Check PE header
        if header[:2] == b'MZ':
            print("PE file detected")
            # Read PE header for architecture info
            
        # Check ELF header
        elif header[:4] == b'\x7fELF':
            print("ELF file detected")
            arch_byte = header[4]
            if arch_byte == 1:
                print("32-bit architecture")
            elif arch_byte == 2:
                print("64-bit architecture")
                
        # Check Mach-O header
        elif header[:4] in [b'\xfe\xed\xfa\xce', b'\xfe\xed\xfa\xcf']:
            print("Mach-O file detected")
            
        else:
            print("Unknown file format")
            print(f"Header: {header[:16].hex()}")
            
    except Exception as e:
        print(f"Error reading file: {e}")

# Manual architecture specification
from qiling.const import QL_ARCH, QL_OS

# For shellcode or when auto-detection fails
ql = Qiling(code=shellcode_bytes,
           archtype=QL_ARCH.X8664,  # Specify manually
           ostype=QL_OS.LINUX,
           rootfs=rootfs_path)
```

### Library Loading Problems

**Error:** `ImportError: DLL load failed` (Windows)
```python
def diagnose_windows_dll_issues():
    """Diagnose Windows DLL loading problems"""
    
    import os
    
    # Check if Windows rootfs is properly set up
    rootfs_dirs = [
        "Windows/System32",
        "Windows/SysWOW64", 
        "Program Files",
        "Users"
    ]
    
    rootfs_base = "examples/rootfs/x86_windows"
    
    for directory in rootfs_dirs:
        full_path = os.path.join(rootfs_base, directory)
        if os.path.exists(full_path):
            dll_count = len([f for f in os.listdir(full_path) if f.endswith('.dll')])
            print(f"{directory}: {dll_count} DLL files")
        else:
            print(f"Missing directory: {full_path}")
    
    # Check for essential DLLs
    essential_dlls = [
        "ntdll.dll", "kernel32.dll", "user32.dll", 
        "advapi32.dll", "msvcrt.dll"
    ]
    
    system32_path = os.path.join(rootfs_base, "Windows/System32")
    if os.path.exists(system32_path):
        available_dlls = os.listdir(system32_path)
        for dll in essential_dlls:
            if dll in available_dlls:
                print(f"✓ {dll} found")
            else:
                print(f"✗ {dll} missing")

# Enable library caching for better performance
ql = Qiling([binary_path], rootfs_path, libcache=True)
```

## Platform-Specific Issues

### Windows Emulation

**Registry Issues:**
```python
def setup_minimal_windows_registry(rootfs_path):
    """Set up minimal Windows registry for emulation"""
    
    import json
    import os
    
    registry_dir = os.path.join(rootfs_path, "registry")
    os.makedirs(registry_dir, exist_ok=True)
    
    # Create minimal registry structure
    minimal_registry = {
        "HKEY_LOCAL_MACHINE": {
            "SOFTWARE": {
                "Microsoft": {
                    "Windows": {
                        "CurrentVersion": {
                            "SystemRoot": "C:\\Windows",
                            "ProgramFilesDir": "C:\\Program Files"
                        }
                    }
                }
            }
        },
        "HKEY_CURRENT_USER": {
            "Environment": {
                "TEMP": "C:\\Users\\User\\AppData\\Local\\Temp",
                "TMP": "C:\\Users\\User\\AppData\\Local\\Temp"
            }
        }
    }
    
    registry_file = os.path.join(registry_dir, "minimal.json")
    with open(registry_file, 'w') as f:
        json.dump(minimal_registry, f, indent=2)
    
    print(f"Created minimal registry: {registry_file}")

# Fix common Windows environment issues
def fix_windows_environment(ql):
    """Fix common Windows environment setup issues"""
    
    # Set up basic environment variables
    env_vars = {
        "SystemRoot": "C:\\Windows",
        "WINDIR": "C:\\Windows", 
        "TEMP": "C:\\Windows\\Temp",
        "TMP": "C:\\Windows\\Temp",
        "USERNAME": "User",
        "COMPUTERNAME": "QILING-PC"
    }
    
    for key, value in env_vars.items():
        ql.env[key] = value
```

### Linux Emulation

**Library Path Issues:**
```python
def diagnose_linux_library_issues(rootfs_path):
    """Diagnose Linux library loading issues"""
    
    import os
    
    # Check common library paths
    lib_paths = [
        "lib",
        "lib64", 
        "usr/lib",
        "usr/lib64",
        "lib/x86_64-linux-gnu",
        "usr/lib/x86_64-linux-gnu"
    ]
    
    for lib_path in lib_paths:
        full_path = os.path.join(rootfs_path, lib_path)
        if os.path.exists(full_path):
            so_files = [f for f in os.listdir(full_path) if f.endswith('.so') or '.so.' in f]
            print(f"{lib_path}: {len(so_files)} library files")
        else:
            print(f"Missing: {lib_path}")
    
    # Check for essential libraries
    essential_libs = [
        "libc.so.6", "ld-linux-x86-64.so.2", "libpthread.so.0",
        "libm.so.6", "libdl.so.2"
    ]
    
    print("\nEssential libraries:")
    for lib in essential_libs:
        found = False
        for lib_path in lib_paths:
            full_lib_path = os.path.join(rootfs_path, lib_path, lib)
            if os.path.exists(full_lib_path):
                print(f"✓ {lib} found in {lib_path}")
                found = True
                break
        if not found:
            print(f"✗ {lib} not found")

# Fix GLIBC version issues
def create_glibc_compatibility_layer(ql):
    """Create GLIBC compatibility layer for version mismatches"""
    
    # Hook problematic GLIBC functions
    def compat_glibc_version(ql):
        return 0  # Return success for version checks
    
    # Common GLIBC compatibility hooks
    glibc_hooks = {
        "__glibc_version": compat_glibc_version,
        "__libc_start_main": lambda ql, *args: None
    }
    
    for symbol, hook in glibc_hooks.items():
        try:
            ql.set_api(symbol, hook)
        except:
            pass  # Symbol may not exist
```

### macOS Emulation

**Framework Loading Issues:**
```python
def diagnose_macos_framework_issues(rootfs_path):
    """Diagnose macOS framework loading issues"""
    
    import os
    
    # Check framework paths
    framework_paths = [
        "System/Library/Frameworks",
        "Library/Frameworks", 
        "usr/lib"
    ]
    
    for fw_path in framework_paths:
        full_path = os.path.join(rootfs_path, fw_path)
        if os.path.exists(full_path):
            frameworks = [d for d in os.listdir(full_path) if d.endswith('.framework')]
            dylibs = [f for f in os.listdir(full_path) if f.endswith('.dylib')]
            print(f"{fw_path}: {len(frameworks)} frameworks, {len(dylibs)} dylibs")
        else:
            print(f"Missing: {fw_path}")

def fix_macos_dyld_issues(ql):
    """Fix common macOS dynamic loader issues"""
    
    # Set up basic dyld environment
    dyld_vars = {
        "DYLD_LIBRARY_PATH": "/usr/lib:/System/Library/Frameworks",
        "DYLD_FRAMEWORK_PATH": "/System/Library/Frameworks"
    }
    
    for key, value in dyld_vars.items():
        ql.env[key] = value
```

## Performance Issues

### Slow Execution

**Diagnosis and Solutions:**
```python
def diagnose_performance_issues(ql):
    """Diagnose and fix performance issues"""
    
    import time
    import psutil
    
    # Check system resources
    cpu_percent = psutil.cpu_percent(interval=1)
    memory = psutil.virtual_memory()
    
    print(f"CPU Usage: {cpu_percent}%")
    print(f"Memory Usage: {memory.percent}%")
    print(f"Available Memory: {memory.available / 1024 / 1024:.1f} MB")
    
    # Performance optimization suggestions
    optimizations = []
    
    if memory.percent > 80:
        optimizations.append("High memory usage - consider using libcache=True")
    
    if cpu_percent > 90:
        optimizations.append("High CPU usage - consider reducing verbosity")
    
    # Check Qiling configuration
    if ql.verbose.value > 1:  # If verbose mode is on
        optimizations.append("Disable verbose mode for better performance")
    
    if hasattr(ql, 'multithread') and not ql.multithread:
        optimizations.append("Consider enabling multithread for better performance")
    
    return optimizations

# Apply performance fixes
def apply_performance_fixes(binary_path, rootfs_path):
    """Apply common performance fixes"""
    
    ql = Qiling([binary_path], rootfs_path,
               verbose=QL_VERBOSE.OFF,  # Disable verbose output
               libcache=True,           # Enable library caching
               console=False)           # Disable console output
    
    # Reduce hook overhead
    def minimal_hook(ql, address, size):
        pass  # Minimal processing
    
    # Only add hooks if absolutely necessary
    # ql.hook_code(minimal_hook)
    
    return ql
```

### Memory Issues

**Memory Leak Detection:**
```python
def detect_memory_leaks(ql):
    """Detect potential memory leaks in Qiling usage"""
    
    import gc
    import tracemalloc
    
    # Start memory tracing
    tracemalloc.start()
    
    # Run your analysis
    ql.run()
    
    # Get memory statistics
    current, peak = tracemalloc.get_traced_memory()
    print(f"Current memory usage: {current / 1024 / 1024:.1f} MB")
    print(f"Peak memory usage: {peak / 1024 / 1024:.1f} MB")
    
    # Get top memory allocations
    snapshot = tracemalloc.take_snapshot()
    top_stats = snapshot.statistics('lineno')
    
    print("\nTop 10 memory allocations:")
    for stat in top_stats[:10]:
        print(stat)
    
    tracemalloc.stop()
    
    # Force garbage collection
    collected = gc.collect()
    print(f"Garbage collected {collected} objects")

def fix_memory_issues():
    """Apply memory optimization fixes"""
    
    import gc
    
    # Optimize garbage collection
    gc.set_threshold(1000, 10, 10)  # More aggressive GC
    
    # Create memory-optimized Qiling instance
    def create_memory_optimized_ql(binary_path, rootfs_path):
        return Qiling([binary_path], rootfs_path,
                     verbose=QL_VERBOSE.OFF,
                     console=False,
                     log_plain=True)
    
    return create_memory_optimized_ql
```

## Network and I/O Issues

### Network Emulation Problems

```python
def diagnose_network_issues(ql):
    """Diagnose network emulation issues"""
    
    # Check if network simulation is working
    def test_network_hook(ql, sockfd, addr_ptr, addrlen):
        print(f"Network connection attempt detected")
        return 0  # Simulate successful connection
    
    # Hook network operations for testing
    ql.set_api("connect", test_network_hook)
    ql.set_api("socket", lambda ql, *args: 1)  # Return valid socket descriptor
    
    # Test DNS resolution
    def test_dns_resolution(ql, hostname_ptr):
        hostname = ql.os.utils.read_string(hostname_ptr)
        print(f"DNS resolution for: {hostname}")
        return 0x7f000001  # Return localhost IP
    
    ql.set_api("gethostbyname", test_dns_resolution)

def fix_file_access_issues(ql):
    """Fix common file access issues"""
    
    # Create missing directories
    import os
    
    common_dirs = [
        "tmp", "var/tmp", "etc", "proc", "sys", "dev"
    ]
    
    for directory in common_dirs:
        full_path = os.path.join(ql.rootfs, directory)
        os.makedirs(full_path, exist_ok=True)
    
    # Set up file system mappings for common paths
    ql.add_fs_mapper("/proc/version", "/dev/null")
    ql.add_fs_mapper("/proc/cpuinfo", "/dev/null")
```

## Error Message Reference

### Common Error Messages and Solutions

| Error Message | Cause | Solution |
|---------------|-------|----------|
| `QlErrorFileNotFound` | Missing binary or rootfs | Check file paths and permissions |
| `QlMemoryMappedError` | Memory allocation failure | Reduce memory usage or increase available RAM |
| `QlErrorArch` | Unsupported architecture | Specify architecture manually |
| `ImportError: No module named` | Missing dependencies | Reinstall Qiling and dependencies |
| `Permission denied` | File permission issues | Check file permissions and ownership |
| `Segmentation fault` | Memory corruption | Enable debugging and check memory access |
| `Timeout` | Execution timeout | Increase timeout or optimize code |

### Debug Mode Troubleshooting

```python
def enable_comprehensive_debugging(binary_path, rootfs_path):
    """Enable comprehensive debugging for troubleshooting"""
    
    from qiling.const import QL_VERBOSE
    
    ql = Qiling([binary_path], rootfs_path,
               verbose=QL_VERBOSE.DEBUG)  # Maximum verbosity
    
    # Enable all debugging hooks
    def debug_hook(ql, address, size):
        try:
            code = ql.mem.read(address, size)
            print(f"PC: 0x{address:x}, Code: {code.hex()}")
        except:
            print(f"PC: 0x{address:x}, Size: {size}")
    
    def memory_debug_hook(ql, access, address, size, value):
        access_type = ["READ", "WRITE", "FETCH"][access - 1]
        print(f"MEM {access_type}: 0x{address:x}, Size: {size}")
    
    # Enable debugging hooks
    ql.hook_code(debug_hook)
    ql.hook_mem_read(memory_debug_hook)
    ql.hook_mem_write(memory_debug_hook)
    
    return ql

# Usage for debugging
def debug_execution(binary_path, rootfs_path):
    """Debug problematic execution"""
    
    ql = enable_comprehensive_debugging(binary_path, rootfs_path)
    
    try:
        ql.run(timeout=30000000)  # 30 second timeout
    except Exception as e:
        print(f"Execution failed: {e}")
        print(f"Last PC: 0x{ql.arch.regs.arch_pc:x}")
        
        # Print register state
        print("Register state:")
        for reg_name in ['rax', 'rbx', 'rcx', 'rdx', 'rsi', 'rdi', 'rsp', 'rbp']:
            try:
                value = getattr(ql.arch.regs, reg_name)
                print(f"  {reg_name}: 0x{value:x}")
            except:
                pass
```

## Getting Help

### Diagnostic Information Collection

```python
def collect_diagnostic_info():
    """Collect comprehensive diagnostic information"""
    
    import sys
    import platform
    import qiling
    
    info = {
        "System Information": {
            "OS": platform.system(),
            "OS Version": platform.release(),
            "Architecture": platform.machine(),
            "Python Version": sys.version,
        },
        "Qiling Information": {
            "Qiling Version": qiling.__version__,
            "Installation Path": qiling.__file__,
        },
        "Dependencies": {}
    }
    
    # Check dependencies
    dependencies = ["unicorn", "capstone", "keystone"]
    for dep in dependencies:
        try:
            module = __import__(dep)
            info["Dependencies"][dep] = getattr(module, "__version__", "Unknown")
        except ImportError:
            info["Dependencies"][dep] = "Not installed"
    
    return info

def generate_bug_report(error_message, binary_path=None, rootfs_path=None):
    """Generate comprehensive bug report"""
    
    import traceback
    
    report = []
    report.append("# Qiling Framework Bug Report")
    report.append("")
    
    # Add diagnostic information
    diag_info = collect_diagnostic_info()
    report.append("## System Information")
    for category, details in diag_info.items():
        report.append(f"### {category}")
        for key, value in details.items():
            report.append(f"- **{key}**: {value}")
        report.append("")
    
    # Add error information
    report.append("## Error Information")
    report.append(f"**Error Message**: {error_message}")
    report.append("")
    
    if binary_path:
        report.append(f"**Binary Path**: {binary_path}")
    if rootfs_path:
        report.append(f"**Rootfs Path**: {rootfs_path}")
    
    # Add stack trace
    report.append("## Stack Trace")
    report.append("```")
    report.append(traceback.format_exc())
    report.append("```")
    
    return "\n".join(report)

# Usage
try:
    ql = Qiling([binary_path], rootfs_path)
    ql.run()
except Exception as e:
    bug_report = generate_bug_report(str(e), binary_path, rootfs_path)
    print(bug_report)
    
    # Save to file
    with open("qiling_bug_report.md", "w") as f:
        f.write(bug_report)
    
    print("\nBug report saved to qiling_bug_report.md")
    print("Please include this file when reporting issues.")
```

### Community Support

**Where to Get Help:**

1. **GitHub Issues**: [https://github.com/qilingframework/qiling/issues](https://github.com/qilingframework/qiling/issues)
   - Search existing issues first
   - Include diagnostic information
   - Provide minimal reproduction example

2. **Telegram Chat**: [https://t.me/qilingframework](https://t.me/qilingframework)
   - Real-time community support
   - Quick questions and discussions

3. **GitHub Discussions**: [https://github.com/qilingframework/qiling/discussions](https://github.com/qilingframework/qiling/discussions)
   - Feature requests
   - General discussions
   - Community Q&A

**When Reporting Issues:**
- Include the output of `collect_diagnostic_info()`
- Provide minimal reproduction example
- Specify expected vs actual behavior
- Include relevant error messages and stack traces
- Test with the latest version of Qiling

This comprehensive troubleshooting guide should help resolve most common issues encountered with Qiling Framework. For complex issues, don't hesitate to reach out to the community with detailed diagnostic information.