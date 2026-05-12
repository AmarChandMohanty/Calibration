# Enterprise Meter Calibration Software
## Complete Architecture, Simulator & Production Code Guide
### Senior C# Architect Reference — .NET 8 | WPF | ADO.NET | SQL Server

---

## Table of Contents

1. [System Overview & Philosophy](#1-system-overview)
2. [Complete Project Structure](#2-project-structure)
3. [Core Abstractions & Interfaces](#3-core-abstractions)
4. [Plugin-Based Bench Architecture](#4-plugin-architecture)
5. [Bench Simulator Architecture](#5-simulator-architecture)
6. [Communication Engine](#6-communication-engine)
7. [Multi-Threading & Concurrency](#7-multithreading)
8. [Calibration Engine](#8-calibration-engine)
9. [ADO.NET Database Layer](#9-database-layer)
10. [SQL Server Schema](#10-sql-schema)
11. [WPF MVVM UI Architecture](#11-ui-architecture)
12. [Error Handling & Resiliency](#12-error-handling)
13. [Logging & Audit System](#13-logging)
14. [Real vs Simulation Mode Switching](#14-mode-switching)
15. [Real Bench Protocol Deep Dive](#15-protocols)

---

## 1. System Overview

### How Real Calibration Labs Work

In industrial utility meter calibration labs, thousands of electricity/gas/water meters pass through test benches daily. A single lab may operate 5–20 calibration benches simultaneously, each holding 48–96 meters. The calibration software orchestrates the entire process: bench communication, meter detection, applying reference voltage/current, capturing meter pulses, computing error percentage, and recording results in a database.

The core challenge is **concurrent multi-bench, multi-meter communication** over heterogeneous protocols (Serial RS232/RS485, TCP/IP, optical) with strict real-time constraints.

### Design Philosophy

```
┌─────────────────────────────────────────────────────────────────┐
│                    OPERATOR / UI LAYER                          │
│              WPF MVVM — Real-time Dashboard                     │
├─────────────────────────────────────────────────────────────────┤
│                  APPLICATION SERVICES LAYER                     │
│     CalibrationOrchestrator  |  SessionManager  |  Scheduler   │
├─────────────────────────────────────────────────────────────────┤
│                CALIBRATION ENGINE (Core Logic)                  │
│     ErrorCalculator  |  ProfileLoader  |  ResultValidator       │
├─────────────────────────────────────────────────────────────────┤
│              BENCH ABSTRACTION LAYER (Plugin)                   │
│   IBenchConnector  |  IMeterReader  |  IProtocolHandler         │
├──────────────┬──────────────┬──────────────┬────────────────────┤
│  ZERA        │  MTE         │  Calmet      │  SimulatedBench    │
│  Adapter     │  Adapter     │  Adapter     │  (Dev/Test Mode)   │
├──────────────┴──────────────┴──────────────┴────────────────────┤
│              COMMUNICATION ENGINE                               │
│     SerialPortManager  |  TcpSocketManager  |  MessageQueue     │
├─────────────────────────────────────────────────────────────────┤
│              DATABASE LAYER (ADO.NET only)                      │
│     SqlConnectionFactory  |  Repositories  |  BulkInsert        │
└─────────────────────────────────────────────────────────────────┘
```

### Real vs Simulation Mode

The entire stack supports a **mode switch** at the DI registration level. Business logic, calibration math, database operations, and UI code are **identical** in both modes. Only the `IBenchConnector` implementation changes.

---

## 2. Complete Project Structure

```
MeterCalibration.sln
│
├── src/
│   ├── MeterCalibration.Core/                    ← Domain model & interfaces
│   │   ├── Interfaces/
│   │   │   ├── IBenchConnector.cs
│   │   │   ├── IMeterReader.cs
│   │   │   ├── IProtocolHandler.cs
│   │   │   ├── ICalibrationEngine.cs
│   │   │   ├── IBenchPlugin.cs
│   │   │   └── ICommunicationChannel.cs
│   │   ├── Models/
│   │   │   ├── Bench.cs
│   │   │   ├── Meter.cs
│   │   │   ├── BenchPort.cs
│   │   │   ├── CalibrationSession.cs
│   │   │   ├── CalibrationResult.cs
│   │   │   ├── CalibrationProfile.cs
│   │   │   ├── MeterReading.cs
│   │   │   └── CommunicationPacket.cs
│   │   ├── Enums/
│   │   │   ├── BenchVendor.cs
│   │   │   ├── MeterStatus.cs
│   │   │   ├── CalibrationPhase.cs
│   │   │   ├── CommunicationProtocol.cs
│   │   │   └── PortStatus.cs
│   │   └── Exceptions/
│   │       ├── BenchCommunicationException.cs
│   │       ├── MeterNotFoundException.cs
│   │       ├── CrcValidationException.cs
│   │       └── CalibrationAbortedException.cs
│   │
│   ├── MeterCalibration.Communication/           ← Raw communication layer
│   │   ├── Serial/
│   │   │   ├── SerialPortManager.cs
│   │   │   ├── RS485BusManager.cs
│   │   │   └── SerialFrameParser.cs
│   │   ├── Tcp/
│   │   │   ├── TcpSocketClient.cs
│   │   │   ├── TcpConnectionPool.cs
│   │   │   └── TcpMessageFramer.cs
│   │   ├── Protocols/
│   │   │   ├── ModbusProtocol.cs
│   │   │   ├── DlmsCosemProtocol.cs
│   │   │   └── OpticalProbeProtocol.cs
│   │   ├── Queue/
│   │   │   ├── MessageQueue.cs
│   │   │   ├── CommandDispatcher.cs
│   │   │   └── ResponseRouter.cs
│   │   └── Retry/
│   │       ├── RetryPolicy.cs
│   │       └── CircuitBreaker.cs
│   │
│   ├── MeterCalibration.BenchAdapters/           ← Vendor-specific plugins
│   │   ├── ZERA/
│   │   │   ├── ZeraBenchConnector.cs
│   │   │   ├── ZeraProtocolHandler.cs
│   │   │   ├── ZeraMeterReader.cs
│   │   │   └── ZeraPacketBuilder.cs
│   │   ├── MTE/
│   │   │   ├── MteBenchConnector.cs
│   │   │   ├── MteProtocolHandler.cs
│   │   │   └── MteMeterReader.cs
│   │   ├── Calmet/
│   │   │   ├── CalmetBenchConnector.cs
│   │   │   └── CalmetProtocolHandler.cs
│   │   ├── Songyang/
│   │   │   ├── SongyangBenchConnector.cs
│   │   │   └── SongyangProtocolHandler.cs
│   │   ├── Jeny/
│   │   │   ├── JenyBenchConnector.cs
│   │   │   └── JenyProtocolHandler.cs
│   │   └── BenchPluginLoader.cs                  ← Dynamic plugin loader
│   │
│   ├── MeterCalibration.Simulation/              ← SIMULATOR (entire subsystem)
│   │   ├── VirtualBench/
│   │   │   ├── VirtualBenchServer.cs
│   │   │   ├── VirtualBenchConfiguration.cs
│   │   │   └── VirtualBenchFactory.cs
│   │   ├── VirtualMeters/
│   │   │   ├── VirtualMeter.cs
│   │   │   ├── VirtualMeterRegistry.cs
│   │   │   └── MeterPersonality.cs
│   │   ├── Engines/
│   │   │   ├── FakeProtocolEngine.cs
│   │   │   ├── PulseGenerator.cs
│   │   │   ├── VoltageCurrentSimulator.cs
│   │   │   ├── ErrorSimulator.cs
│   │   │   ├── CommunicationDelaySimulator.cs
│   │   │   └── CommandResponseEngine.cs
│   │   ├── SimulatedBenchConnector.cs            ← IBenchConnector implementation
│   │   └── SimulationScenarios/
│   │       ├── NormalOperationScenario.cs
│   │       ├── HighFailureScenario.cs
│   │       └── TimeoutStormScenario.cs
│   │
│   ├── MeterCalibration.CalibrationEngine/       ← Core calibration math
│   │   ├── CalibrationOrchestrator.cs
│   │   ├── ErrorCalculator.cs
│   │   ├── ProfileManager.cs
│   │   ├── ResultValidator.cs
│   │   └── ParallelCalibrationRunner.cs
│   │
│   ├── MeterCalibration.Database/                ← ADO.NET only
│   │   ├── Infrastructure/
│   │   │   ├── SqlConnectionFactory.cs
│   │   │   ├── DbTransaction.cs
│   │   │   └── BulkInsertHelper.cs
│   │   ├── Repositories/
│   │   │   ├── BenchRepository.cs
│   │   │   ├── MeterRepository.cs
│   │   │   ├── CalibrationSessionRepository.cs
│   │   │   ├── CalibrationResultRepository.cs
│   │   │   ├── CommunicationLogRepository.cs
│   │   │   └── AuditLogRepository.cs
│   │   └── StoredProcedures/
│   │       └── (SP definitions referenced in repo code)
│   │
│   ├── MeterCalibration.Services/                ← Application services
│   │   ├── BenchDiscoveryService.cs
│   │   ├── SessionManagementService.cs
│   │   ├── NotificationService.cs
│   │   └── OperatorAuditService.cs
│   │
│   ├── MeterCalibration.Logging/                 ← Structured logging
│   │   ├── CalibrationLogger.cs
│   │   ├── CommunicationTraceLogger.cs
│   │   └── LogCorrelationScope.cs
│   │
│   └── MeterCalibration.UI/                      ← WPF application
│       ├── App.xaml / App.xaml.cs
│       ├── Bootstrap/
│       │   ├── DependencyContainer.cs            ← DI registration
│       │   └── StartupConfiguration.cs
│       ├── ViewModels/
│       │   ├── MainDashboardViewModel.cs
│       │   ├── BenchPanelViewModel.cs
│       │   ├── MeterGridViewModel.cs
│       │   ├── CalibrationProgressViewModel.cs
│       │   └── CommunicationLogViewModel.cs
│       ├── Views/
│       │   ├── MainDashboard.xaml
│       │   ├── BenchPanel.xaml
│       │   ├── MeterGrid.xaml
│       │   └── CommunicationLog.xaml
│       └── Converters/
│           └── StatusToColorConverter.cs
│
├── tests/
│   ├── MeterCalibration.UnitTests/
│   └── MeterCalibration.IntegrationTests/
│
└── tools/
    └── BenchAdapters/                            ← External plugin DLLs dropped here
```

---

## 3. Core Abstractions & Interfaces

```csharp
// ============================================================
// FILE: Core/Interfaces/IBenchConnector.cs
// ============================================================
namespace MeterCalibration.Core.Interfaces;

/// <summary>
/// Primary contract for all bench vendors (ZERA, MTE, Calmet, Simulated, etc.)
/// Every vendor adapter MUST implement this. Business logic only talks to this interface.
/// </summary>
public interface IBenchConnector : IAsyncDisposable
{
    string BenchId { get; }
    BenchVendor Vendor { get; }
    BenchConnectionState ConnectionState { get; }

    /// <summary>Connect to the physical (or virtual) bench hardware.</summary>
    Task<BenchConnectionResult> ConnectAsync(BenchConnectionParameters parameters,
        CancellationToken ct = default);

    Task DisconnectAsync(CancellationToken ct = default);

    /// <summary>Scan all ports and return detected meter positions.</summary>
    Task<IReadOnlyList<BenchPort>> ScanPortsAsync(CancellationToken ct = default);

    /// <summary>Apply voltage/current test point to a specific port set.</summary>
    Task ApplyTestPointAsync(TestPoint testPoint, IEnumerable<int> portNumbers,
        CancellationToken ct = default);

    /// <summary>Read current pulse count from bench for a port.</summary>
    Task<PulseReading> ReadPulsesAsync(int portNumber, CancellationToken ct = default);

    /// <summary>Send a raw command and await structured response.</summary>
    Task<BenchResponse> SendCommandAsync(BenchCommand command,
        CancellationToken ct = default);

    /// <summary>Health check — confirms bench is alive and responsive.</summary>
    Task<bool> PingAsync(CancellationToken ct = default);

    event EventHandler<BenchStateChangedEventArgs>? StateChanged;
    event EventHandler<CommunicationErrorEventArgs>? CommunicationError;
}

// ============================================================
// FILE: Core/Interfaces/IMeterReader.cs
// ============================================================
public interface IMeterReader
{
    Task<MeterIdentity> ReadIdentityAsync(BenchPort port, CancellationToken ct = default);
    Task<MeterReading> ReadInstantaneousAsync(BenchPort port, CancellationToken ct = default);
    Task<IReadOnlyList<MeterReading>> ReadBatchAsync(
        IEnumerable<BenchPort> ports,
        int maxConcurrency,
        CancellationToken ct = default);
}

// ============================================================
// FILE: Core/Interfaces/IProtocolHandler.cs
// ============================================================
public interface IProtocolHandler
{
    CommunicationProtocol Protocol { get; }
    byte[] BuildCommandFrame(BenchCommand command);
    ParseResult ParseResponseFrame(ReadOnlySpan<byte> rawData);
    bool ValidateCrc(ReadOnlySpan<byte> frame);
    byte ComputeCrc(ReadOnlySpan<byte> data);
}

// ============================================================
// FILE: Core/Interfaces/ICalibrationEngine.cs
// ============================================================
public interface ICalibrationEngine
{
    Task<CalibrationResult> ExecuteAsync(
        CalibrationJob job,
        IProgress<CalibrationProgress> progress,
        CancellationToken ct = default);
}

// ============================================================
// FILE: Core/Interfaces/IBenchPlugin.cs
// ============================================================
/// <summary>
/// Entry point for dynamically loaded bench adapter DLLs.
/// Each external vendor DLL exports exactly one IBenchPlugin.
/// </summary>
public interface IBenchPlugin
{
    string PluginName { get; }
    string Version { get; }
    BenchVendor[] SupportedVendors { get; }
    IBenchConnector CreateConnector(BenchConfiguration config);
    IProtocolHandler CreateProtocolHandler();
    IMeterReader CreateMeterReader(IBenchConnector connector);
}

// ============================================================
// FILE: Core/Models/BenchCommand.cs
// ============================================================
public sealed record BenchCommand
{
    public required string CommandId { get; init; }        // Correlation ID
    public required BenchCommandType Type { get; init; }
    public required byte[] Payload { get; init; }
    public TimeSpan Timeout { get; init; } = TimeSpan.FromSeconds(5);
    public int MaxRetries { get; init; } = 3;
    public required int TargetPort { get; init; }
    public DateTimeOffset IssuedAt { get; init; } = DateTimeOffset.UtcNow;
}

public sealed record BenchResponse
{
    public required string CommandId { get; init; }
    public required bool Success { get; init; }
    public required byte[] RawData { get; init; }
    public required TimeSpan RoundTripTime { get; init; }
    public AckStatus AckStatus { get; init; }
    public string? ErrorMessage { get; init; }
}
```

---

## 4. Plugin-Based Bench Architecture

### Plugin Loader — Dynamic Assembly Loading

```csharp
// ============================================================
// FILE: BenchAdapters/BenchPluginLoader.cs
// ============================================================
namespace MeterCalibration.BenchAdapters;

public sealed class BenchPluginLoader
{
    private readonly string _pluginDirectory;
    private readonly ICalibrationLogger _logger;
    private readonly ConcurrentDictionary<BenchVendor, IBenchPlugin> _loadedPlugins = new();

    public BenchPluginLoader(string pluginDirectory, ICalibrationLogger logger)
    {
        _pluginDirectory = pluginDirectory;
        _logger = logger;
    }

    /// <summary>
    /// Scans the plugin directory and loads all valid IBenchPlugin implementations.
    /// Called once at application startup. New benches = drop DLL + restart.
    /// </summary>
    public void LoadAllPlugins()
    {
        var dllFiles = Directory.GetFiles(_pluginDirectory, "*.BenchAdapter.dll");

        foreach (var dllPath in dllFiles)
        {
            try
            {
                // Use isolated AssemblyLoadContext so plugins can't clash
                var context = new PluginAssemblyLoadContext(dllPath);
                var assembly = context.LoadFromAssemblyPath(dllPath);

                var pluginType = assembly.GetTypes()
                    .FirstOrDefault(t => typeof(IBenchPlugin).IsAssignableFrom(t)
                                         && !t.IsAbstract && !t.IsInterface);

                if (pluginType is null)
                {
                    _logger.LogWarning("No IBenchPlugin found in {Dll}", dllPath);
                    continue;
                }

                var plugin = (IBenchPlugin)Activator.CreateInstance(pluginType)!;

                foreach (var vendor in plugin.SupportedVendors)
                {
                    _loadedPlugins[vendor] = plugin;
                    _logger.LogInfo("Loaded plugin {Plugin} v{Version} for vendor {Vendor}",
                        plugin.PluginName, plugin.Version, vendor);
                }
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Failed to load plugin from {Dll}", dllPath);
            }
        }

        // Always register the built-in simulator — never requires a DLL
        var simulatorPlugin = new SimulatedBenchPlugin();
        _loadedPlugins[BenchVendor.Simulated] = simulatorPlugin;
    }

    public IBenchConnector CreateConnector(BenchVendor vendor, BenchConfiguration config)
    {
        if (!_loadedPlugins.TryGetValue(vendor, out var plugin))
            throw new BenchPluginNotFoundException(
                $"No plugin loaded for vendor {vendor}. Drop the adapter DLL in {_pluginDirectory}");

        return plugin.CreateConnector(config);
    }

    public IReadOnlyDictionary<BenchVendor, IBenchPlugin> GetLoadedPlugins()
        => _loadedPlugins;
}

// Isolated load context prevents DLL version conflicts between vendor adapters
internal sealed class PluginAssemblyLoadContext : AssemblyLoadContext
{
    private readonly AssemblyDependencyResolver _resolver;

    public PluginAssemblyLoadContext(string pluginPath)
        : base(isCollectible: true)
    {
        _resolver = new AssemblyDependencyResolver(pluginPath);
    }

    protected override Assembly? Load(AssemblyName assemblyName)
    {
        var path = _resolver.ResolveAssemblyToPath(assemblyName);
        return path is not null ? LoadFromAssemblyPath(path) : null;
    }
}
```

### ZERA Bench Connector (Real Hardware)

```csharp
// ============================================================
// FILE: BenchAdapters/ZERA/ZeraBenchConnector.cs
// ============================================================
namespace MeterCalibration.BenchAdapters.ZERA;

/// <summary>
/// ZERA benches communicate via TCP/IP with a proprietary ASCII-framed protocol.
/// Default port: 8001. ZERA uses STX/ETX framing with LRC checksum.
/// Commands are ASCII strings: "CMD:SCAN_PORTS\r\n", responses: "RSP:OK:data\r\n"
/// </summary>
public sealed class ZeraBenchConnector : IBenchConnector
{
    private readonly ZeraProtocolHandler _protocol;
    private readonly TcpSocketClient _socket;
    private readonly MessageQueue _messageQueue;
    private readonly ICalibrationLogger _logger;
    private readonly SemaphoreSlim _commandLock = new(1, 1);
    private BenchConnectionState _state = BenchConnectionState.Disconnected;

    public string BenchId { get; }
    public BenchVendor Vendor => BenchVendor.ZERA;
    public BenchConnectionState ConnectionState => _state;

    public event EventHandler<BenchStateChangedEventArgs>? StateChanged;
    public event EventHandler<CommunicationErrorEventArgs>? CommunicationError;

    public ZeraBenchConnector(
        string benchId,
        ZeraProtocolHandler protocol,
        TcpSocketClient socket,
        MessageQueue messageQueue,
        ICalibrationLogger logger)
    {
        BenchId = benchId;
        _protocol = protocol;
        _socket = socket;
        _messageQueue = messageQueue;
        _logger = logger;
    }

    public async Task<BenchConnectionResult> ConnectAsync(
        BenchConnectionParameters parameters, CancellationToken ct = default)
    {
        using var scope = _logger.BeginScope("ZeraConnect", BenchId);
        try
        {
            _state = BenchConnectionState.Connecting;
            NotifyStateChange(_state);

            // ZERA uses TCP/IP. Open socket to bench controller PC.
            await _socket.ConnectAsync(parameters.IpAddress, parameters.Port, ct);

            // Send handshake — ZERA requires authentication
            var authCommand = new BenchCommand
            {
                CommandId = Guid.NewGuid().ToString("N"),
                Type = BenchCommandType.Authenticate,
                Payload = _protocol.BuildAuthFrame(parameters.AccessCode ?? "ZERA_DEFAULT"),
                TargetPort = 0,
                Timeout = TimeSpan.FromSeconds(10)
            };

            var authResponse = await SendCommandAsync(authCommand, ct);

            if (!authResponse.Success)
            {
                _state = BenchConnectionState.AuthFailed;
                NotifyStateChange(_state);
                return BenchConnectionResult.Failed("ZERA authentication rejected");
            }

            // Start background reader loop
            _ = Task.Run(() => ReadLoopAsync(ct), ct);

            _state = BenchConnectionState.Connected;
            NotifyStateChange(_state);
            _logger.LogInfo("ZERA bench {Id} connected at {Ip}:{Port}", BenchId,
                parameters.IpAddress, parameters.Port);

            return BenchConnectionResult.Ok(BenchId);
        }
        catch (Exception ex)
        {
            _state = BenchConnectionState.Error;
            NotifyStateChange(_state);
            _logger.LogError(ex, "ZERA connection failed for bench {Id}", BenchId);
            return BenchConnectionResult.Failed(ex.Message);
        }
    }

    public async Task<IReadOnlyList<BenchPort>> ScanPortsAsync(CancellationToken ct = default)
    {
        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.ScanPorts,
            Payload = _protocol.BuildCommandFrame(new BenchCommand
            {
                CommandId = Guid.NewGuid().ToString("N"),
                Type = BenchCommandType.ScanPorts,
                Payload = _protocol.BuildRawCommand("SCAN_PORTS", Array.Empty<byte>()),
                TargetPort = 0
            }),
            TargetPort = 0,
            Timeout = TimeSpan.FromSeconds(30)
        };

        var response = await SendCommandWithRetryAsync(cmd, ct);
        return _protocol.ParsePortScanResponse(response.RawData);
    }

    public async Task ApplyTestPointAsync(TestPoint testPoint,
        IEnumerable<int> portNumbers, CancellationToken ct = default)
    {
        var ports = portNumbers.ToArray();
        var payload = _protocol.BuildTestPointFrame(testPoint, ports);

        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.ApplyTestPoint,
            Payload = payload,
            TargetPort = -1, // broadcast to port group
            Timeout = TimeSpan.FromSeconds(15)
        };

        var resp = await SendCommandWithRetryAsync(cmd, ct);
        if (!resp.Success)
            throw new BenchCommunicationException(
                $"ZERA ApplyTestPoint failed: {resp.ErrorMessage}");
    }

    public async Task<PulseReading> ReadPulsesAsync(int portNumber, CancellationToken ct = default)
    {
        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.ReadPulses,
            Payload = _protocol.BuildRawCommand("READ_PULSES", BitConverter.GetBytes(portNumber)),
            TargetPort = portNumber,
            Timeout = TimeSpan.FromSeconds(5)
        };

        var resp = await SendCommandAsync(cmd, ct);
        return _protocol.ParsePulseReading(resp.RawData, portNumber);
    }

    public async Task<BenchResponse> SendCommandAsync(BenchCommand command, CancellationToken ct = default)
    {
        // Only one command in-flight at a time per connector (ZERA is half-duplex at protocol level)
        await _commandLock.WaitAsync(ct);
        try
        {
            var sw = System.Diagnostics.Stopwatch.StartNew();
            await _socket.SendAsync(command.Payload, ct);

            using var timeoutCts = CancellationTokenSource.CreateLinkedTokenSource(ct);
            timeoutCts.CancelAfter(command.Timeout);

            var rawResponse = await _messageQueue.DequeueResponseAsync(
                command.CommandId, timeoutCts.Token);

            sw.Stop();

            if (rawResponse is null)
                return new BenchResponse
                {
                    CommandId = command.CommandId,
                    Success = false,
                    RawData = Array.Empty<byte>(),
                    RoundTripTime = sw.Elapsed,
                    AckStatus = AckStatus.Timeout,
                    ErrorMessage = "Command timed out"
                };

            var ack = _protocol.ExtractAck(rawResponse);
            return new BenchResponse
            {
                CommandId = command.CommandId,
                Success = ack == AckStatus.Ack,
                RawData = rawResponse,
                RoundTripTime = sw.Elapsed,
                AckStatus = ack
            };
        }
        finally
        {
            _commandLock.Release();
        }
    }

    private async Task<BenchResponse> SendCommandWithRetryAsync(
        BenchCommand command, CancellationToken ct)
    {
        var policy = new RetryPolicy(command.MaxRetries, baseDelay: TimeSpan.FromMilliseconds(500));
        return await policy.ExecuteAsync(async () =>
        {
            var resp = await SendCommandAsync(command, ct);
            if (!resp.Success && resp.AckStatus == AckStatus.Timeout)
                throw new TimeoutException($"Command {command.Type} timed out");
            return resp;
        }, ct);
    }

    private async Task ReadLoopAsync(CancellationToken ct)
    {
        // Continuously reads from the TCP stream, parses frames, routes to waiting commands
        var buffer = new byte[4096];
        var accumulated = new List<byte>();

        while (!ct.IsCancellationRequested && _socket.IsConnected)
        {
            try
            {
                var read = await _socket.ReceiveAsync(buffer, ct);
                if (read == 0) break; // Connection closed

                accumulated.AddRange(buffer.AsSpan(0, read));

                // Try to extract complete frames (ZERA: STX...ETX framing)
                while (TryExtractFrame(accumulated, out var frame, out var consumed))
                {
                    accumulated.RemoveRange(0, consumed);

                    if (!_protocol.ValidateCrc(frame))
                    {
                        _logger.LogWarning("CRC mismatch in frame from bench {Id}", BenchId);
                        CommunicationError?.Invoke(this, new CommunicationErrorEventArgs
                        { Error = "CRC validation failed", RawData = frame });
                        continue;
                    }

                    var cmdId = _protocol.ExtractCommandId(frame);
                    await _messageQueue.EnqueueResponseAsync(cmdId, frame);
                }
            }
            catch (OperationCanceledException) { break; }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Read loop error on bench {Id}", BenchId);
                await TryReconnectAsync(ct);
            }
        }
    }

    private bool TryExtractFrame(List<byte> buffer, out byte[] frame, out int consumed)
    {
        // ZERA frame: 0x02 (STX) ... 0x03 (ETX) [1-byte LRC]
        const byte STX = 0x02, ETX = 0x03;
        frame = Array.Empty<byte>();
        consumed = 0;

        int stx = buffer.IndexOf(STX);
        if (stx < 0) return false;

        int etx = buffer.IndexOf(ETX, stx + 1);
        if (etx < 0) return false;

        consumed = etx + 2; // include LRC byte after ETX
        frame = buffer.Skip(stx).Take(consumed - stx).ToArray();
        return true;
    }

    private async Task TryReconnectAsync(CancellationToken ct)
    {
        _state = BenchConnectionState.Reconnecting;
        NotifyStateChange(_state);

        for (int attempt = 1; attempt <= 5; attempt++)
        {
            await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, attempt)), ct);
            try
            {
                if (await PingAsync(ct))
                {
                    _state = BenchConnectionState.Connected;
                    NotifyStateChange(_state);
                    return;
                }
            }
            catch { /* continue retrying */ }
        }

        _state = BenchConnectionState.Error;
        NotifyStateChange(_state);
    }

    public async Task<bool> PingAsync(CancellationToken ct = default)
    {
        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.Heartbeat,
            Payload = _protocol.BuildRawCommand("PING", Array.Empty<byte>()),
            TargetPort = 0,
            Timeout = TimeSpan.FromSeconds(3)
        };
        var resp = await SendCommandAsync(cmd, ct);
        return resp.Success;
    }

    public async Task DisconnectAsync(CancellationToken ct = default)
    {
        _state = BenchConnectionState.Disconnecting;
        NotifyStateChange(_state);
        await _socket.DisconnectAsync(ct);
        _state = BenchConnectionState.Disconnected;
        NotifyStateChange(_state);
    }

    private void NotifyStateChange(BenchConnectionState newState) =>
        StateChanged?.Invoke(this, new BenchStateChangedEventArgs { NewState = newState });

    public async ValueTask DisposeAsync()
    {
        await DisconnectAsync();
        _socket.Dispose();
        _commandLock.Dispose();
    }
}
```

---

## 5. Simulator Architecture

The simulator is the most important component for development. It runs a real TCP server on localhost, responds with properly structured packets, simulates timing, failures, and parallel meters. Business logic code has **zero awareness** of whether it's talking to hardware or simulator.

### VirtualBenchServer

```csharp
// ============================================================
// FILE: Simulation/VirtualBench/VirtualBenchServer.cs
// ============================================================
namespace MeterCalibration.Simulation.VirtualBench;

/// <summary>
/// Spins up a TCP listener on localhost that simulates a real calibration bench.
/// The business-layer BenchConnector talks to THIS exactly as it would to real hardware.
/// 
/// Architecture:
///   TcpListener (port 8099) 
///     → for each client connection → ClientSession
///       → reads commands → FakeProtocolEngine
///         → routes to VirtualMeter instances
///           → generates realistic responses with delays
/// </summary>
public sealed class VirtualBenchServer : IAsyncDisposable
{
    private readonly VirtualBenchConfiguration _config;
    private readonly VirtualMeterRegistry _meterRegistry;
    private readonly FakeProtocolEngine _protocolEngine;
    private readonly ErrorSimulator _errorSimulator;
    private readonly CommunicationDelaySimulator _delaySimulator;
    private readonly ICalibrationLogger _logger;

    private TcpListener? _listener;
    private CancellationTokenSource? _serverCts;
    private readonly ConcurrentDictionary<string, ClientSession> _activeSessions = new();

    // Semaphore limits concurrent port-level operations (mimics real bench limitations)
    private readonly SemaphoreSlim _portOperationLimiter;

    public VirtualBenchServer(
        VirtualBenchConfiguration config,
        VirtualMeterRegistry meterRegistry,
        FakeProtocolEngine protocolEngine,
        ErrorSimulator errorSimulator,
        CommunicationDelaySimulator delaySimulator,
        ICalibrationLogger logger)
    {
        _config = config;
        _meterRegistry = meterRegistry;
        _protocolEngine = protocolEngine;
        _errorSimulator = errorSimulator;
        _delaySimulator = delaySimulator;
        _logger = logger;
        _portOperationLimiter = new SemaphoreSlim(
            config.MaxConcurrentPortOperations,
            config.MaxConcurrentPortOperations);
    }

    public async Task StartAsync(CancellationToken ct = default)
    {
        _serverCts = CancellationTokenSource.CreateLinkedTokenSource(ct);

        // Populate virtual meters
        await _meterRegistry.InitializeAsync(_config, _serverCts.Token);

        _listener = new TcpListener(IPAddress.Loopback, _config.ListenPort);
        _listener.Start();

        _logger.LogInfo("VirtualBenchServer started on port {Port} with {Count} virtual meters",
            _config.ListenPort, _config.PortCount);

        // Start heartbeat broadcaster (real benches do this)
        _ = Task.Run(() => HeartbeatBroadcastLoopAsync(_serverCts.Token), _serverCts.Token);

        // Accept client connections
        while (!_serverCts.Token.IsCancellationRequested)
        {
            try
            {
                var client = await _listener.AcceptTcpClientAsync(_serverCts.Token);
                var sessionId = Guid.NewGuid().ToString("N")[..8];
                var session = new ClientSession(
                    sessionId, client, _protocolEngine,
                    _meterRegistry, _errorSimulator, _delaySimulator,
                    _portOperationLimiter, _logger);

                _activeSessions[sessionId] = session;
                _ = Task.Run(() => session.HandleAsync(_serverCts.Token), _serverCts.Token)
                        .ContinueWith(_ => _activeSessions.TryRemove(sessionId, out _));

                _logger.LogInfo("Simulator accepted connection {SessionId}", sessionId);
            }
            catch (OperationCanceledException) { break; }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Simulator accept loop error");
            }
        }
    }

    private async Task HeartbeatBroadcastLoopAsync(CancellationToken ct)
    {
        // Real benches send periodic status broadcasts
        while (!ct.IsCancellationRequested)
        {
            await Task.Delay(_config.HeartbeatInterval, ct);
            var heartbeatFrame = _protocolEngine.BuildHeartbeatFrame(_meterRegistry.GetStatus());

            foreach (var session in _activeSessions.Values)
            {
                try { await session.SendUnsolicitedAsync(heartbeatFrame, ct); }
                catch { /* session may have disconnected */ }
            }
        }
    }

    public VirtualBenchStatus GetStatus() => new()
    {
        ActiveSessions = _activeSessions.Count,
        MeterCount = _config.PortCount,
        ConnectedMeters = _meterRegistry.GetConnectedCount(),
        ServerPort = _config.ListenPort
    };

    public async ValueTask DisposeAsync()
    {
        _serverCts?.Cancel();
        _listener?.Stop();
        await Task.WhenAll(_activeSessions.Values.Select(s => s.DisposeAsync().AsTask()));
        _serverCts?.Dispose();
        _portOperationLimiter.Dispose();
    }
}

// ============================================================
// Handles one connected client (one calibration software instance)
// ============================================================
internal sealed class ClientSession : IAsyncDisposable
{
    private readonly string _sessionId;
    private readonly TcpClient _client;
    private readonly FakeProtocolEngine _protocol;
    private readonly VirtualMeterRegistry _meterRegistry;
    private readonly ErrorSimulator _errorSim;
    private readonly CommunicationDelaySimulator _delaySim;
    private readonly SemaphoreSlim _portLimiter;
    private readonly ICalibrationLogger _logger;
    private readonly NetworkStream _stream;
    private readonly SemaphoreSlim _writeLock = new(1, 1);
    private readonly Channel<byte[]> _sendChannel;

    public ClientSession(string sessionId, TcpClient client,
        FakeProtocolEngine protocol, VirtualMeterRegistry meterRegistry,
        ErrorSimulator errorSim, CommunicationDelaySimulator delaySim,
        SemaphoreSlim portLimiter, ICalibrationLogger logger)
    {
        _sessionId = sessionId;
        _client = client;
        _protocol = protocol;
        _meterRegistry = meterRegistry;
        _errorSim = errorSim;
        _delaySim = delaySim;
        _portLimiter = portLimiter;
        _logger = logger;
        _stream = client.GetStream();
        _sendChannel = Channel.CreateBounded<byte[]>(new BoundedChannelOptions(256)
        {
            FullMode = BoundedChannelFullMode.Wait
        });
    }

    public async Task HandleAsync(CancellationToken ct)
    {
        // Start writer pump (serializes all sends through channel — avoids write race conditions)
        var writerTask = Task.Run(() => WritePumpAsync(ct), ct);

        var buffer = new byte[8192];
        var accumulated = new List<byte>(capacity: 1024);

        try
        {
            while (!ct.IsCancellationRequested && _client.Connected)
            {
                var read = await _stream.ReadAsync(buffer, ct);
                if (read == 0) break;

                accumulated.AddRange(buffer.AsSpan(0, read));

                while (_protocol.TryExtractFrame(accumulated, out var frame, out var consumed))
                {
                    accumulated.RemoveRange(0, consumed);

                    // Process each command on ThreadPool — don't block reader loop
                    _ = Task.Run(() => ProcessCommandAsync(frame, ct), ct);
                }
            }
        }
        catch (OperationCanceledException) { }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Client session {Id} read error", _sessionId);
        }
        finally
        {
            _sendChannel.Writer.Complete();
            await writerTask;
        }
    }

    private async Task ProcessCommandAsync(byte[] frame, CancellationToken ct)
    {
        // 1. Parse command from frame
        var command = _protocol.ParseCommand(frame);

        // 2. Simulate communication delay (real benches have processing time)
        var delay = _delaySim.GetDelay(command.Type);
        if (delay > TimeSpan.Zero)
            await Task.Delay(delay, ct);

        // 3. Possibly inject error (simulates real failures)
        if (_errorSim.ShouldInjectError(command.Type, out var errorType))
        {
            var errorFrame = _protocol.BuildErrorResponse(command.CommandId, errorType);
            await EnqueueSendAsync(errorFrame, ct);
            return;
        }

        // 4. Route to appropriate handler
        await _portLimiter.WaitAsync(ct);
        try
        {
            var responseFrame = command.Type switch
            {
                BenchCommandType.Authenticate     => HandleAuth(command),
                BenchCommandType.ScanPorts        => await HandleScanPortsAsync(command, ct),
                BenchCommandType.ApplyTestPoint   => await HandleApplyTestPointAsync(command, ct),
                BenchCommandType.ReadPulses       => await HandleReadPulsesAsync(command, ct),
                BenchCommandType.Heartbeat        => HandlePing(command),
                _ => _protocol.BuildNackResponse(command.CommandId, "Unknown command")
            };

            await EnqueueSendAsync(responseFrame, ct);
        }
        finally
        {
            _portLimiter.Release();
        }
    }

    private byte[] HandleAuth(ParsedCommand command)
    {
        // Simulator always accepts auth (configurable to fail in ErrorSimulator)
        return _protocol.BuildAckResponse(command.CommandId, Array.Empty<byte>());
    }

    private async Task<byte[]> HandleScanPortsAsync(ParsedCommand command, CancellationToken ct)
    {
        await Task.Delay(TimeSpan.FromMilliseconds(200), ct); // Real bench scan takes ~200ms
        var portData = _meterRegistry.GetAllPorts();
        return _protocol.BuildPortScanResponse(command.CommandId, portData);
    }

    private async Task<byte[]> HandleApplyTestPointAsync(ParsedCommand command, CancellationToken ct)
    {
        var testPoint = _protocol.ParseTestPoint(command.Payload);

        // Tell all relevant virtual meters to update their state
        var affectedPorts = _protocol.ParsePortList(command.Payload);
        await _meterRegistry.ApplyTestPointAsync(affectedPorts, testPoint, ct);

        await Task.Delay(TimeSpan.FromMilliseconds(150), ct); // Bench relay switching time
        return _protocol.BuildAckResponse(command.CommandId, Array.Empty<byte>());
    }

    private async Task<byte[]> HandleReadPulsesAsync(ParsedCommand command, CancellationToken ct)
    {
        var portNumber = BitConverter.ToInt32(command.Payload, 0);
        var meter = _meterRegistry.GetMeter(portNumber);

        if (meter is null)
            return _protocol.BuildNackResponse(command.CommandId, "Meter not found");

        var pulses = await meter.GetCurrentPulsesAsync(ct);
        var payload = BitConverter.GetBytes((long)pulses);
        return _protocol.BuildAckResponse(command.CommandId, payload);
    }

    private byte[] HandlePing(ParsedCommand command) =>
        _protocol.BuildAckResponse(command.CommandId, new byte[] { 0x4F, 0x4B }); // "OK"

    private async Task WritePumpAsync(CancellationToken ct)
    {
        await foreach (var data in _sendChannel.Reader.ReadAllAsync(ct))
        {
            try
            {
                await _writeLock.WaitAsync(ct);
                await _stream.WriteAsync(data, ct);
                await _stream.FlushAsync(ct);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Write pump error in session {Id}", _sessionId);
                break;
            }
            finally { _writeLock.Release(); }
        }
    }

    public async Task SendUnsolicitedAsync(byte[] data, CancellationToken ct) =>
        await _sendChannel.Writer.WriteAsync(data, ct);

    private async ValueTask EnqueueSendAsync(byte[] data, CancellationToken ct) =>
        await _sendChannel.Writer.WriteAsync(data, ct);

    public async ValueTask DisposeAsync()
    {
        _client.Dispose();
        _writeLock.Dispose();
    }
}
```

### VirtualMeter — Realistic Meter Simulation

```csharp
// ============================================================
// FILE: Simulation/VirtualMeters/VirtualMeter.cs
// ============================================================
namespace MeterCalibration.Simulation.VirtualMeters;

/// <summary>
/// Simulates a single electricity meter attached to a bench port.
/// Has realistic behavior: generates pulses based on applied load,
/// has a simulated error percentage, can go offline, can have unstable comms.
/// </summary>
public sealed class VirtualMeter
{
    private readonly MeterPersonality _personality;
    private readonly PulseGenerator _pulseGen;
    private readonly Random _random = Random.Shared;

    private long _pulseCount;
    private TestPoint? _currentTestPoint;
    private MeterStatus _status = MeterStatus.Idle;
    private DateTimeOffset _lastRead = DateTimeOffset.UtcNow;

    // Simulated intrinsic error: -0.5% to +0.5% (typical for old meters)
    private readonly double _intrinsicErrorPercent;

    public int PortNumber { get; }
    public string SerialNumber { get; }
    public MeterType MeterType { get; }

    public VirtualMeter(int portNumber, MeterPersonality personality)
    {
        PortNumber = portNumber;
        _personality = personality;
        _pulseGen = new PulseGenerator(personality.PulseConstant);
        SerialNumber = $"SIM-{portNumber:D4}-{Guid.NewGuid().ToString("N")[..6].ToUpper()}";
        MeterType = personality.MeterType;

        // Each meter has slightly different error — simulates real-world variance
        _intrinsicErrorPercent = (_random.NextDouble() - 0.5) * personality.MaxIntrinsicError;
    }

    public async Task ApplyTestPointAsync(TestPoint tp, CancellationToken ct)
    {
        _currentTestPoint = tp;
        _status = MeterStatus.UnderTest;

        // Simulate meter wake-up and response time
        await Task.Delay(_personality.WakeUpDelay, ct);
    }

    /// <summary>
    /// Returns current pulse count. Pulses accumulate based on applied test point and time elapsed.
    /// This is the core simulation: Energy = Power × Time → Pulses = Energy × PulseConstant
    /// </summary>
    public async Task<long> GetCurrentPulsesAsync(CancellationToken ct)
    {
        // Simulate occasional read delays
        if (_personality.HasUnstableComms && _random.NextDouble() < _personality.LatencyProbability)
            await Task.Delay(TimeSpan.FromMilliseconds(_random.Next(50, 2000)), ct);

        // Simulate meter going offline
        if (_personality.CanGoOffline && _random.NextDouble() < _personality.OfflineProbability)
        {
            _status = MeterStatus.Offline;
            throw new VirtualMeterOfflineException(PortNumber, SerialNumber);
        }

        // Simulate partial response / corrupt data
        if (_personality.HasCrcErrors && _random.NextDouble() < _personality.CrcErrorProbability)
            throw new CrcValidationException($"Simulated CRC error on port {PortNumber}");

        if (_currentTestPoint is null)
            return _pulseCount;

        // Calculate accumulated pulses since last read
        var now = DateTimeOffset.UtcNow;
        var elapsed = (now - _lastRead).TotalSeconds;
        _lastRead = now;

        // Power = V × I × PF. Apply intrinsic error to simulate real meter behavior.
        var referencePower = _currentTestPoint.Voltage
                           * _currentTestPoint.Current
                           * _currentTestPoint.PowerFactor;

        var actualPower = referencePower * (1.0 + _intrinsicErrorPercent / 100.0);
        var energyWh = actualPower * elapsed / 3600.0;
        var newPulses = _pulseGen.EnergyToPulses(energyWh);

        Interlocked.Add(ref _pulseCount, newPulses);
        return Interlocked.Read(ref _pulseCount);
    }

    public MeterStatus GetStatus() => _status;

    public BenchPort ToBenchPort() => new()
    {
        PortNumber = PortNumber,
        Status = _status == MeterStatus.Offline ? PortStatus.Offline : PortStatus.MeterAttached,
        MeterSerialNumber = SerialNumber,
        MeterType = MeterType
    };
}

// ============================================================
// FILE: Simulation/Engines/PulseGenerator.cs
// ============================================================
public sealed class PulseGenerator
{
    private readonly double _pulseConstantPerKwh; // e.g., 1000 imp/kWh

    public PulseGenerator(double pulseConstantPerKwh)
    {
        _pulseConstantPerKwh = pulseConstantPerKwh;
    }

    public long EnergyToPulses(double energyWh)
    {
        var energyKwh = energyWh / 1000.0;
        return (long)(energyKwh * _pulseConstantPerKwh);
    }

    public double PulsesToEnergy(long pulses)
    {
        return pulses / _pulseConstantPerKwh; // kWh
    }
}

// ============================================================
// FILE: Simulation/Engines/ErrorSimulator.cs
// ============================================================
public sealed class ErrorSimulator
{
    private readonly SimulationErrorConfiguration _config;
    private readonly Random _rng = Random.Shared;

    public ErrorSimulator(SimulationErrorConfiguration config)
    {
        _config = config;
    }

    public bool ShouldInjectError(BenchCommandType commandType, out SimulatedErrorType errorType)
    {
        errorType = SimulatedErrorType.None;

        if (!_config.ErrorsEnabled)
            return false;

        var roll = _rng.NextDouble();

        // Timeouts are most common failure in real labs
        if (roll < _config.TimeoutProbability)
        {
            errorType = SimulatedErrorType.Timeout;
            return true;
        }

        roll = _rng.NextDouble();
        if (roll < _config.NackProbability)
        {
            errorType = SimulatedErrorType.Nack;
            return true;
        }

        roll = _rng.NextDouble();
        if (roll < _config.PacketCorruptionProbability)
        {
            errorType = SimulatedErrorType.PacketCorruption;
            return true;
        }

        return false;
    }
}

// ============================================================
// FILE: Simulation/Engines/CommunicationDelaySimulator.cs
// ============================================================
public sealed class CommunicationDelaySimulator
{
    private readonly SimulationDelayConfiguration _config;
    private readonly Random _rng = Random.Shared;

    public CommunicationDelaySimulator(SimulationDelayConfiguration config)
    {
        _config = config;
    }

    public TimeSpan GetDelay(BenchCommandType commandType)
    {
        var baseMs = commandType switch
        {
            BenchCommandType.ScanPorts      => _config.ScanDelayMs,
            BenchCommandType.ApplyTestPoint => _config.TestPointDelayMs,
            BenchCommandType.ReadPulses     => _config.ReadDelayMs,
            BenchCommandType.Authenticate   => _config.AuthDelayMs,
            BenchCommandType.Heartbeat      => 5,
            _ => _config.DefaultDelayMs
        };

        // Add jitter to simulate network/hardware variance
        var jitter = (_rng.NextDouble() - 0.5) * _config.JitterFactorMs;
        var total = Math.Max(0, baseMs + jitter);

        // Occasionally simulate a slow bench
        if (_rng.NextDouble() < _config.SlowResponseProbability)
            total += _config.SlowResponseExtraMs;

        return TimeSpan.FromMilliseconds(total);
    }
}
```

### SimulatedBenchConnector — The Bridge

```csharp
// ============================================================
// FILE: Simulation/SimulatedBenchConnector.cs
// ============================================================
namespace MeterCalibration.Simulation;

/// <summary>
/// IBenchConnector implementation that talks to VirtualBenchServer.
/// From the calibration engine's perspective, this is identical to ZeraBenchConnector.
/// Under the hood it connects to localhost TCP (VirtualBenchServer).
/// </summary>
public sealed class SimulatedBenchConnector : IBenchConnector
{
    private readonly TcpSocketClient _socket;
    private readonly FakeProtocolEngine _protocol;
    private readonly MessageQueue _messageQueue;
    private readonly ICalibrationLogger _logger;
    private readonly SemaphoreSlim _commandLock = new(1, 1);
    private BenchConnectionState _state = BenchConnectionState.Disconnected;

    public string BenchId { get; }
    public BenchVendor Vendor => BenchVendor.Simulated;
    public BenchConnectionState ConnectionState => _state;

    public event EventHandler<BenchStateChangedEventArgs>? StateChanged;
    public event EventHandler<CommunicationErrorEventArgs>? CommunicationError;

    public SimulatedBenchConnector(string benchId, ICalibrationLogger logger)
    {
        BenchId = benchId;
        _logger = logger;
        _socket = new TcpSocketClient();
        _protocol = new FakeProtocolEngine();
        _messageQueue = new MessageQueue();
    }

    public async Task<BenchConnectionResult> ConnectAsync(
        BenchConnectionParameters parameters, CancellationToken ct = default)
    {
        // Connects to VirtualBenchServer on localhost
        var simParams = parameters with { IpAddress = "127.0.0.1", Port = 8099 };

        _state = BenchConnectionState.Connecting;
        NotifyStateChange(_state);

        await _socket.ConnectAsync(simParams.IpAddress, simParams.Port, ct);
        _ = Task.Run(() => ReadLoopAsync(ct), ct);

        // Auth always succeeds in simulation
        var auth = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.Authenticate,
            Payload = _protocol.BuildAuthFrame("SIMULATED"),
            TargetPort = 0
        };
        var authResp = await SendCommandAsync(auth, ct);

        _state = authResp.Success
            ? BenchConnectionState.Connected
            : BenchConnectionState.AuthFailed;
        NotifyStateChange(_state);

        _logger.LogInfo("Simulated bench {Id} connected", BenchId);
        return authResp.Success
            ? BenchConnectionResult.Ok(BenchId)
            : BenchConnectionResult.Failed("Sim auth failed");
    }

    // All other methods delegate identically to ZeraBenchConnector pattern
    // (ScanPortsAsync, ApplyTestPointAsync, ReadPulsesAsync, SendCommandAsync)
    // — omitted here for brevity, they're structurally identical

    public async Task<IReadOnlyList<BenchPort>> ScanPortsAsync(CancellationToken ct = default)
    {
        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.ScanPorts,
            Payload = _protocol.BuildRawCommand("SCAN_PORTS", Array.Empty<byte>()),
            TargetPort = 0,
            Timeout = TimeSpan.FromSeconds(10)
        };
        var resp = await SendCommandAsync(cmd, ct);
        return _protocol.ParsePortScanResponse(resp.RawData);
    }

    public async Task ApplyTestPointAsync(TestPoint testPoint,
        IEnumerable<int> portNumbers, CancellationToken ct = default)
    {
        var payload = _protocol.BuildTestPointFrame(testPoint, portNumbers.ToArray());
        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.ApplyTestPoint,
            Payload = payload,
            TargetPort = -1
        };
        await SendCommandAsync(cmd, ct);
    }

    public async Task<PulseReading> ReadPulsesAsync(int portNumber, CancellationToken ct = default)
    {
        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.ReadPulses,
            Payload = BitConverter.GetBytes(portNumber),
            TargetPort = portNumber,
            Timeout = TimeSpan.FromSeconds(5)
        };
        var resp = await SendCommandAsync(cmd, ct);
        return _protocol.ParsePulseReading(resp.RawData, portNumber);
    }

    public async Task<BenchResponse> SendCommandAsync(BenchCommand command, CancellationToken ct = default)
    {
        await _commandLock.WaitAsync(ct);
        try
        {
            await _socket.SendAsync(command.Payload, ct);
            using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
            cts.CancelAfter(command.Timeout);
            var raw = await _messageQueue.DequeueResponseAsync(command.CommandId, cts.Token);
            var ack = _protocol.ExtractAck(raw ?? Array.Empty<byte>());
            return new BenchResponse
            {
                CommandId = command.CommandId,
                Success = ack == AckStatus.Ack,
                RawData = raw ?? Array.Empty<byte>(),
                RoundTripTime = TimeSpan.Zero,
                AckStatus = ack
            };
        }
        finally { _commandLock.Release(); }
    }

    public async Task<bool> PingAsync(CancellationToken ct = default)
    {
        var cmd = new BenchCommand
        {
            CommandId = Guid.NewGuid().ToString("N"),
            Type = BenchCommandType.Heartbeat,
            Payload = _protocol.BuildRawCommand("PING", Array.Empty<byte>()),
            TargetPort = 0,
            Timeout = TimeSpan.FromSeconds(3)
        };
        var resp = await SendCommandAsync(cmd, ct);
        return resp.Success;
    }

    public async Task DisconnectAsync(CancellationToken ct = default)
    {
        await _socket.DisconnectAsync(ct);
        _state = BenchConnectionState.Disconnected;
        NotifyStateChange(_state);
    }

    private async Task ReadLoopAsync(CancellationToken ct)
    {
        var buffer = new byte[4096];
        var accumulated = new List<byte>();

        while (!ct.IsCancellationRequested)
        {
            try
            {
                var read = await _socket.ReceiveAsync(buffer, ct);
                if (read == 0) break;
                accumulated.AddRange(buffer.AsSpan(0, read));

                while (_protocol.TryExtractFrame(accumulated, out var frame, out var consumed))
                {
                    accumulated.RemoveRange(0, consumed);
                    if (!_protocol.ValidateCrc(frame))
                    {
                        CommunicationError?.Invoke(this, new CommunicationErrorEventArgs
                        { Error = "CRC mismatch", RawData = frame });
                        continue;
                    }
                    var cmdId = _protocol.ExtractCommandId(frame);
                    await _messageQueue.EnqueueResponseAsync(cmdId, frame);
                }
            }
            catch (OperationCanceledException) { break; }
        }
    }

    private void NotifyStateChange(BenchConnectionState s) =>
        StateChanged?.Invoke(this, new BenchStateChangedEventArgs { NewState = s });

    public async ValueTask DisposeAsync()
    {
        await DisconnectAsync();
        _socket.Dispose();
        _commandLock.Dispose();
    }
}
```

---

## 6. Communication Engine

### TCP Socket Client with Async I/O

```csharp
// ============================================================
// FILE: Communication/Tcp/TcpSocketClient.cs
// ============================================================
namespace MeterCalibration.Communication.Tcp;

public sealed class TcpSocketClient : IDisposable
{
    private Socket? _socket;
    private NetworkStream? _stream;
    private bool _disposed;

    public bool IsConnected => _socket?.Connected ?? false;

    public async Task ConnectAsync(string host, int port, CancellationToken ct = default)
    {
        _socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
        _socket.NoDelay = true;          // Critical for low-latency command/response
        _socket.ReceiveTimeout = 10_000;
        _socket.SendTimeout = 10_000;
        _socket.SetSocketOption(SocketOptionLevel.Socket, SocketOptionName.KeepAlive, true);

        await _socket.ConnectAsync(host, port, ct);
        _stream = new NetworkStream(_socket, ownsSocket: false);
    }

    public async ValueTask<int> ReceiveAsync(byte[] buffer, CancellationToken ct)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        return await _stream!.ReadAsync(buffer.AsMemory(), ct);
    }

    public async ValueTask SendAsync(byte[] data, CancellationToken ct)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        await _stream!.WriteAsync(data.AsMemory(), ct);
        await _stream.FlushAsync(ct);
    }

    public async Task DisconnectAsync(CancellationToken ct = default)
    {
        if (_socket?.Connected == true)
        {
            _socket.Shutdown(SocketShutdown.Both);
            await _socket.DisconnectAsync(true, ct);
        }
    }

    public void Dispose()
    {
        if (_disposed) return;
        _disposed = true;
        _stream?.Dispose();
        _socket?.Dispose();
    }
}

// ============================================================
// FILE: Communication/Queue/MessageQueue.cs
// ============================================================
/// <summary>
/// Correlates async command sends with async responses.
/// When the read loop receives data, it routes it to whoever is waiting
/// for that CommandId. Eliminates need for locking entire socket for each command.
/// </summary>
public sealed class MessageQueue : IDisposable
{
    private readonly ConcurrentDictionary<string, TaskCompletionSource<byte[]>> _pending = new();

    public Task<byte[]?> DequeueResponseAsync(string commandId, CancellationToken ct)
    {
        var tcs = _pending.GetOrAdd(commandId,
            _ => new TaskCompletionSource<byte[]>(TaskCreationOptions.RunContinuationsAsynchronously));

        ct.Register(() =>
        {
            if (_pending.TryRemove(commandId, out var removed))
                removed.TrySetResult(Array.Empty<byte>()); // return empty on timeout
        });

        return tcs.Task!;
    }

    public ValueTask EnqueueResponseAsync(string commandId, byte[] data)
    {
        if (_pending.TryRemove(commandId, out var tcs))
            tcs.TrySetResult(data);
        return ValueTask.CompletedTask;
    }

    public void Dispose()
    {
        foreach (var tcs in _pending.Values)
            tcs.TrySetCanceled();
        _pending.Clear();
    }
}

// ============================================================
// FILE: Communication/Retry/RetryPolicy.cs
// ============================================================
public sealed class RetryPolicy
{
    private readonly int _maxRetries;
    private readonly TimeSpan _baseDelay;
    private readonly double _backoffMultiplier;

    public RetryPolicy(int maxRetries, TimeSpan baseDelay, double backoffMultiplier = 2.0)
    {
        _maxRetries = maxRetries;
        _baseDelay = baseDelay;
        _backoffMultiplier = backoffMultiplier;
    }

    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation, CancellationToken ct)
    {
        Exception? lastEx = null;
        for (int attempt = 0; attempt <= _maxRetries; attempt++)
        {
            try
            {
                return await operation();
            }
            catch (OperationCanceledException) { throw; }
            catch (Exception ex)
            {
                lastEx = ex;
                if (attempt == _maxRetries) break;

                var delay = TimeSpan.FromMilliseconds(
                    _baseDelay.TotalMilliseconds * Math.Pow(_backoffMultiplier, attempt));
                await Task.Delay(delay, ct);
            }
        }
        throw new RetryExhaustedException($"Failed after {_maxRetries} retries", lastEx!);
    }
}
```

---

## 7. Multi-Threading & Concurrency

This is the most critical section. In a 48-meter bench, you cannot communicate serially — that would take 48× the time. You need carefully bounded concurrency.

### ParallelCalibrationRunner

```csharp
// ============================================================
// FILE: CalibrationEngine/ParallelCalibrationRunner.cs
// ============================================================
namespace MeterCalibration.CalibrationEngine;

/// <summary>
/// Orchestrates parallel calibration of all meters on a bench.
/// 
/// Key design decisions:
/// 1. SemaphoreSlim limits concurrent communications (bench hardware limit)
/// 2. Channels used as producer-consumer queues
/// 3. CancellationToken propagated everywhere
/// 4. Failed meters are isolated, not allowed to block others
/// 5. ThreadPool tasks — never create raw Thread objects
/// 
/// For a 48-port bench:
///   - MaxConcurrentMeterComms = 8 (bench serial bus limitation)
///   - So 8 meters communicate simultaneously
///   - Others wait in Channel queue
///   - Total throughput: much better than serial, respects hardware limits
/// </summary>
public sealed class ParallelCalibrationRunner
{
    private readonly IBenchConnector _bench;
    private readonly ICalibrationEngine _engine;
    private readonly ErrorCalculator _errorCalc;
    private readonly ICalibrationLogger _logger;

    // This is the CRITICAL throttle. Real benches have RS485 bus limits,
    // optical multiplexer limits, or software concurrency limits.
    // ZERA: typically 8-12 concurrent. MTE: up to 16. Must be configurable.
    private readonly SemaphoreSlim _communicationThrottle;

    public ParallelCalibrationRunner(
        IBenchConnector bench,
        ICalibrationEngine engine,
        ErrorCalculator errorCalc,
        CalibrationConfiguration config,
        ICalibrationLogger logger)
    {
        _bench = bench;
        _engine = engine;
        _errorCalc = errorCalc;
        _logger = logger;
        _communicationThrottle = new SemaphoreSlim(
            config.MaxConcurrentMeterCommunications,
            config.MaxConcurrentMeterCommunications);
    }

    /// <summary>
    /// Runs calibration for all ports in parallel with concurrency control.
    /// 
    /// Flow per meter:
    ///   1. Acquire semaphore slot
    ///   2. Apply test point on bench
    ///   3. Wait for stabilization
    ///   4. Read pulses (multiple readings for averaging)
    ///   5. Calculate error %
    ///   6. Validate result
    ///   7. Store to DB
    ///   8. Update UI
    ///   9. Release semaphore slot
    /// </summary>
    public async Task<BatchCalibrationResult> RunBatchAsync(
        IReadOnlyList<BenchPort> ports,
        CalibrationProfile profile,
        IProgress<BatchCalibrationProgress> progress,
        CancellationToken ct = default)
    {
        var results = new ConcurrentBag<CalibrationResult>();
        var failedPorts = new ConcurrentBag<int>();

        // Channel-based work queue — meters are "produced" here, workers "consume"
        var workChannel = Channel.CreateBounded<BenchPort>(new BoundedChannelOptions(ports.Count)
        {
            FullMode = BoundedChannelFullMode.Wait,
            SingleReader = false,
            SingleWriter = true
        });

        // Fill the channel with all ports
        _ = Task.Run(async () =>
        {
            foreach (var port in ports)
                await workChannel.Writer.WriteAsync(port, ct);
            workChannel.Writer.Complete();
        }, ct);

        // Determine number of worker tasks
        // Workers = min(ports.Count, MaxConcurrentMeterCommunications × 2)
        // More workers than semaphore slots = some always ready to acquire immediately
        int workerCount = Math.Min(ports.Count,
            _communicationThrottle.CurrentCount * 2);
        workerCount = Math.Max(workerCount, 4); // At least 4 workers

        var workers = Enumerable.Range(0, workerCount)
            .Select(_ => Task.Run(() => WorkerLoopAsync(
                workChannel.Reader, profile, results, failedPorts, progress, ct), ct))
            .ToArray();

        await Task.WhenAll(workers);

        return new BatchCalibrationResult
        {
            Results = results.ToList(),
            FailedPortNumbers = failedPorts.ToList(),
            TotalPorts = ports.Count,
            CompletedAt = DateTimeOffset.UtcNow
        };
    }

    private async Task WorkerLoopAsync(
        ChannelReader<BenchPort> reader,
        CalibrationProfile profile,
        ConcurrentBag<CalibrationResult> results,
        ConcurrentBag<int> failedPorts,
        IProgress<BatchCalibrationProgress> progress,
        CancellationToken ct)
    {
        await foreach (var port in reader.ReadAllAsync(ct))
        {
            // Acquire communication slot — this is where throttling happens
            await _communicationThrottle.WaitAsync(ct);
            try
            {
                var result = await CalibratePortAsync(port, profile, ct);
                results.Add(result);

                if (!result.Passed)
                    failedPorts.Add(port.PortNumber);

                progress.Report(new BatchCalibrationProgress
                {
                    PortNumber = port.PortNumber,
                    Status = result.Passed ? "PASS" : "FAIL",
                    ErrorPercent = result.ErrorPercent,
                    Completed = results.Count
                });
            }
            catch (OperationCanceledException) { throw; }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Calibration failed for port {Port}", port.PortNumber);
                failedPorts.Add(port.PortNumber);
                results.Add(CalibrationResult.Faulted(port.PortNumber, ex.Message));
            }
            finally
            {
                _communicationThrottle.Release();
            }
        }
    }

    private async Task<CalibrationResult> CalibratePortAsync(
        BenchPort port, CalibrationProfile profile, CancellationToken ct)
    {
        using var correlationScope = _logger.BeginScope("CalibratePort", port.PortNumber.ToString());

        // Phase 1: Apply test point
        await _bench.ApplyTestPointAsync(profile.TestPoint, new[] { port.PortNumber }, ct);

        // Phase 2: Stabilization wait (real bench needs time for reference to settle)
        await Task.Delay(profile.StabilizationDelay, ct);

        // Phase 3: Multi-sample pulse reading for accuracy
        var pulseReadings = new List<PulseReading>();
        for (int sample = 0; sample < profile.SampleCount; sample++)
        {
            var reading = await _bench.ReadPulsesAsync(port.PortNumber, ct);
            pulseReadings.Add(reading);
            if (sample < profile.SampleCount - 1)
                await Task.Delay(profile.SampleInterval, ct);
        }

        // Phase 4: Error calculation
        var errorPercent = _errorCalc.Calculate(
            pulseReadings, profile.TestPoint, profile.MeterConstant);

        // Phase 5: Validation
        bool passed = Math.Abs(errorPercent) <= profile.MaxAllowedErrorPercent;

        return new CalibrationResult
        {
            PortNumber = port.PortNumber,
            MeterSerialNumber = port.MeterSerialNumber,
            ErrorPercent = errorPercent,
            Passed = passed,
            TestPoint = profile.TestPoint,
            SampleCount = profile.SampleCount,
            TestedAt = DateTimeOffset.UtcNow,
            BenchId = _bench.BenchId
        };
    }
}

// ============================================================
// FILE: CalibrationEngine/ErrorCalculator.cs
// ============================================================
public sealed class ErrorCalculator
{
    /// <summary>
    /// Core calibration math. Error% = (Meter - Reference) / Reference × 100
    /// 
    /// Reference energy = TestPoint.Power × TestDuration
    /// Meter energy = PulseCount / PulseConstant
    /// Error% = (MeterEnergy - ReferenceEnergy) / ReferenceEnergy × 100
    /// </summary>
    public double Calculate(
        IReadOnlyList<PulseReading> readings,
        TestPoint testPoint,
        double meterPulseConstant)
    {
        if (readings.Count == 0)
            throw new ArgumentException("No pulse readings provided");

        // Use first and last reading for delta calculation
        var firstReading = readings.First();
        var lastReading = readings.Last();

        var deltaPulses = lastReading.PulseCount - firstReading.PulseCount;
        var elapsedSeconds = (lastReading.ReadAt - firstReading.ReadAt).TotalSeconds;

        if (elapsedSeconds <= 0)
            throw new InvalidOperationException("Invalid reading timestamps");

        // Reference power from bench test point (W)
        var referencePowerW = testPoint.Voltage * testPoint.Current * testPoint.PowerFactor;

        // Reference energy in Wh over the measurement period
        var referenceEnergyWh = referencePowerW * elapsedSeconds / 3600.0;

        // Meter measured energy in Wh (pulses ÷ pulse constant per kWh → kWh → Wh)
        var meterEnergyWh = (deltaPulses / meterPulseConstant) * 1000.0;

        // Error percentage
        return (meterEnergyWh - referenceEnergyWh) / referenceEnergyWh * 100.0;
    }
}
```

---

## 8. Calibration Engine — Full Workflow

```csharp
// ============================================================
// FILE: CalibrationEngine/CalibrationOrchestrator.cs
// ============================================================
namespace MeterCalibration.CalibrationEngine;

/// <summary>
/// Top-level orchestrator for a complete calibration session.
/// Called by the ViewModel when operator clicks "Start Calibration".
/// 
/// Full workflow:
///   Connect → ScanPorts → LoadProfile → ParallelCalibrate → StoreResults → UpdateUI
/// </summary>
public sealed class CalibrationOrchestrator
{
    private readonly BenchPluginLoader _pluginLoader;
    private readonly ParallelCalibrationRunnerFactory _runnerFactory;
    private readonly CalibrationSessionRepository _sessionRepo;
    private readonly CalibrationResultRepository _resultRepo;
    private readonly CommunicationLogRepository _commLogRepo;
    private readonly ProfileManager _profileManager;
    private readonly ICalibrationLogger _logger;

    public CalibrationOrchestrator(
        BenchPluginLoader pluginLoader,
        ParallelCalibrationRunnerFactory runnerFactory,
        CalibrationSessionRepository sessionRepo,
        CalibrationResultRepository resultRepo,
        CommunicationLogRepository commLogRepo,
        ProfileManager profileManager,
        ICalibrationLogger logger)
    {
        _pluginLoader = pluginLoader;
        _runnerFactory = runnerFactory;
        _sessionRepo = sessionRepo;
        _resultRepo = resultRepo;
        _commLogRepo = commLogRepo;
        _profileManager = profileManager;
        _logger = logger;
    }

    public async Task<CalibrationSessionSummary> ExecuteSessionAsync(
        CalibrationSessionRequest request,
        IProgress<SessionProgress> uiProgress,
        CancellationToken ct = default)
    {
        var sessionId = Guid.NewGuid();
        using var sessionScope = _logger.BeginScope("Session", sessionId.ToString());

        // Step 1: Create session record in DB
        var session = await _sessionRepo.CreateAsync(new CalibrationSession
        {
            SessionId = sessionId,
            BenchId = request.BenchId,
            BenchVendor = request.Vendor,
            ProfileId = request.ProfileId,
            OperatorId = request.OperatorId,
            StartedAt = DateTimeOffset.UtcNow,
            Status = SessionStatus.Initializing
        }, ct);

        uiProgress.Report(new SessionProgress { Phase = "Connecting to bench..." });

        try
        {
            // Step 2: Get connector (real or simulated based on request.Vendor)
            await using var connector = _pluginLoader.CreateConnector(
                request.Vendor, request.ConnectionConfig);

            connector.CommunicationError += async (_, e) =>
            {
                await _commLogRepo.LogAsync(new CommunicationLogEntry
                {
                    SessionId = sessionId,
                    Timestamp = DateTimeOffset.UtcNow,
                    Direction = "RECV_ERROR",
                    RawData = e.RawData,
                    ErrorMessage = e.Error
                }, CancellationToken.None);
            };

            // Step 3: Connect
            var connResult = await connector.ConnectAsync(request.ConnectionConfig, ct);
            if (!connResult.Success)
            {
                await _sessionRepo.UpdateStatusAsync(sessionId, SessionStatus.ConnectionFailed, ct);
                return CalibrationSessionSummary.Failed(sessionId, connResult.ErrorMessage);
            }

            await _sessionRepo.UpdateStatusAsync(sessionId, SessionStatus.Connected, ct);
            uiProgress.Report(new SessionProgress { Phase = "Scanning ports..." });

            // Step 4: Scan ports — detect which meters are attached
            var ports = await connector.ScanPortsAsync(ct);
            var activePorts = ports.Where(p => p.Status == PortStatus.MeterAttached).ToList();

            _logger.LogInfo("Session {Id}: Found {Count} active meters", sessionId, activePorts.Count);
            uiProgress.Report(new SessionProgress
            {
                Phase = $"Detected {activePorts.Count} meters. Loading profile..."
            });

            // Step 5: Load calibration profile
            var profile = await _profileManager.LoadAsync(request.ProfileId, ct);
            await _sessionRepo.UpdateStatusAsync(sessionId, SessionStatus.Running, ct);
            uiProgress.Report(new SessionProgress { Phase = "Running parallel calibration..." });

            // Step 6: Run parallel calibration
            var runner = _runnerFactory.Create(connector, profile);
            var batchProgress = new Progress<BatchCalibrationProgress>(p =>
                uiProgress.Report(new SessionProgress
                {
                    Phase = $"Calibrating port {p.PortNumber}",
                    CompletedCount = p.Completed,
                    TotalCount = activePorts.Count,
                    LastErrorPercent = p.ErrorPercent,
                    LastPortStatus = p.Status
                }));

            var batchResult = await runner.RunBatchAsync(activePorts, profile, batchProgress, ct);

            uiProgress.Report(new SessionProgress { Phase = "Storing results..." });

            // Step 7: Bulk insert results to SQL Server
            await _resultRepo.BulkInsertAsync(sessionId, batchResult.Results, ct);

            // Step 8: Update session summary
            await _sessionRepo.CompleteAsync(new CalibrationSessionCompletion
            {
                SessionId = sessionId,
                CompletedAt = DateTimeOffset.UtcNow,
                TotalMeters = activePorts.Count,
                PassedMeters = batchResult.Results.Count(r => r.Passed),
                FailedMeters = batchResult.FailedPortNumbers.Count,
                Status = SessionStatus.Completed
            }, ct);

            uiProgress.Report(new SessionProgress { Phase = "Complete" });

            return new CalibrationSessionSummary
            {
                SessionId = sessionId,
                TotalMeters = activePorts.Count,
                Passed = batchResult.Results.Count(r => r.Passed),
                Failed = batchResult.FailedPortNumbers.Count,
                Duration = DateTimeOffset.UtcNow - session.StartedAt,
                Success = true
            };
        }
        catch (OperationCanceledException)
        {
            await _sessionRepo.UpdateStatusAsync(sessionId, SessionStatus.Cancelled, ct);
            return CalibrationSessionSummary.Cancelled(sessionId);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Session {Id} failed", sessionId);
            await _sessionRepo.UpdateStatusAsync(sessionId, SessionStatus.Error, CancellationToken.None);
            return CalibrationSessionSummary.Failed(sessionId, ex.Message);
        }
    }
}
```

---

## 9. ADO.NET Database Layer

### Connection Factory

```csharp
// ============================================================
// FILE: Database/Infrastructure/SqlConnectionFactory.cs
// ============================================================
namespace MeterCalibration.Database.Infrastructure;

public sealed class SqlConnectionFactory
{
    private readonly string _connectionString;

    public SqlConnectionFactory(string connectionString)
    {
        _connectionString = connectionString;
    }

    /// <summary>
    /// Opens a connection and returns it. Caller is responsible for disposal.
    /// Connection pooling is handled automatically by ADO.NET connection pool.
    /// Do NOT store connections — open/use/close per operation.
    /// </summary>
    public async Task<SqlConnection> OpenAsync(CancellationToken ct = default)
    {
        var conn = new SqlConnection(_connectionString);
        await conn.OpenAsync(ct);
        return conn;
    }

    /// <summary>
    /// Opens a connection and begins a transaction. Wraps both in a scope.
    /// </summary>
    public async Task<(SqlConnection Connection, SqlTransaction Transaction)>
        OpenTransactionAsync(IsolationLevel isolation = IsolationLevel.ReadCommitted,
                             CancellationToken ct = default)
    {
        var conn = await OpenAsync(ct);
        var tx = (SqlTransaction)await conn.BeginTransactionAsync(isolation, ct);
        return (conn, tx);
    }
}

// ============================================================
// FILE: Database/Repositories/CalibrationResultRepository.cs
// ============================================================
public sealed class CalibrationResultRepository
{
    private readonly SqlConnectionFactory _factory;
    private readonly ICalibrationLogger _logger;

    public CalibrationResultRepository(SqlConnectionFactory factory, ICalibrationLogger logger)
    {
        _factory = factory;
        _logger = logger;
    }

    /// <summary>
    /// Bulk inserts calibration results using SqlBulkCopy.
    /// For 96-meter benches, individual inserts are too slow. Bulk insert is 100× faster.
    /// </summary>
    public async Task BulkInsertAsync(
        Guid sessionId,
        IReadOnlyList<CalibrationResult> results,
        CancellationToken ct = default)
    {
        if (results.Count == 0) return;

        // Build DataTable from results
        var table = BuildResultsDataTable(sessionId, results);

        await using var conn = await _factory.OpenAsync(ct);

        var bulkCopy = new SqlBulkCopy(conn)
        {
            DestinationTableName = "dbo.CalibrationResult",
            BatchSize = 500,
            BulkCopyTimeout = 60
        };

        // Map DataTable columns to SQL columns
        bulkCopy.ColumnMappings.Add("SessionId", "SessionId");
        bulkCopy.ColumnMappings.Add("PortNumber", "PortNumber");
        bulkCopy.ColumnMappings.Add("MeterSerial", "MeterSerial");
        bulkCopy.ColumnMappings.Add("ErrorPercent", "ErrorPercent");
        bulkCopy.ColumnMappings.Add("Passed", "Passed");
        bulkCopy.ColumnMappings.Add("TestedAt", "TestedAt");
        bulkCopy.ColumnMappings.Add("TestPointVoltage", "TestPointVoltage");
        bulkCopy.ColumnMappings.Add("TestPointCurrent", "TestPointCurrent");
        bulkCopy.ColumnMappings.Add("TestPointPF", "TestPointPF");
        bulkCopy.ColumnMappings.Add("BenchId", "BenchId");

        await bulkCopy.WriteToServerAsync(table, ct);

        _logger.LogInfo("Bulk inserted {Count} calibration results for session {Id}",
            results.Count, sessionId);
    }

    private DataTable BuildResultsDataTable(Guid sessionId, IReadOnlyList<CalibrationResult> results)
    {
        var table = new DataTable();
        table.Columns.Add("SessionId", typeof(Guid));
        table.Columns.Add("PortNumber", typeof(int));
        table.Columns.Add("MeterSerial", typeof(string));
        table.Columns.Add("ErrorPercent", typeof(double));
        table.Columns.Add("Passed", typeof(bool));
        table.Columns.Add("TestedAt", typeof(DateTimeOffset));
        table.Columns.Add("TestPointVoltage", typeof(double));
        table.Columns.Add("TestPointCurrent", typeof(double));
        table.Columns.Add("TestPointPF", typeof(double));
        table.Columns.Add("BenchId", typeof(string));

        foreach (var r in results)
        {
            table.Rows.Add(
                sessionId, r.PortNumber, r.MeterSerialNumber,
                r.ErrorPercent, r.Passed, r.TestedAt,
                r.TestPoint.Voltage, r.TestPoint.Current, r.TestPoint.PowerFactor,
                r.BenchId);
        }

        return table;
    }

    /// <summary>Uses stored procedure for single result with full transaction.</summary>
    public async Task InsertAsync(Guid sessionId, CalibrationResult result, CancellationToken ct = default)
    {
        await using var conn = await _factory.OpenAsync(ct);
        await using var cmd = new SqlCommand("sp_InsertCalibrationResult", conn)
        {
            CommandType = CommandType.StoredProcedure,
            CommandTimeout = 30
        };

        cmd.Parameters.Add("@SessionId", SqlDbType.UniqueIdentifier).Value = sessionId;
        cmd.Parameters.Add("@PortNumber", SqlDbType.Int).Value = result.PortNumber;
        cmd.Parameters.Add("@MeterSerial", SqlDbType.NVarChar, 50).Value = result.MeterSerialNumber;
        cmd.Parameters.Add("@ErrorPercent", SqlDbType.Float).Value = result.ErrorPercent;
        cmd.Parameters.Add("@Passed", SqlDbType.Bit).Value = result.Passed;
        cmd.Parameters.Add("@TestedAt", SqlDbType.DateTimeOffset).Value = result.TestedAt;
        cmd.Parameters.Add("@TestPointVoltage", SqlDbType.Float).Value = result.TestPoint.Voltage;
        cmd.Parameters.Add("@TestPointCurrent", SqlDbType.Float).Value = result.TestPoint.Current;
        cmd.Parameters.Add("@TestPointPF", SqlDbType.Float).Value = result.TestPoint.PowerFactor;
        cmd.Parameters.Add("@BenchId", SqlDbType.NVarChar, 50).Value = result.BenchId;

        await cmd.ExecuteNonQueryAsync(ct);
    }

    public async Task<IReadOnlyList<CalibrationResult>> GetBySessionAsync(
        Guid sessionId, CancellationToken ct = default)
    {
        var results = new List<CalibrationResult>();

        await using var conn = await _factory.OpenAsync(ct);
        await using var cmd = new SqlCommand(
            @"SELECT r.*, tp.Voltage, tp.Current, tp.PowerFactor
              FROM dbo.CalibrationResult r
              WHERE r.SessionId = @SessionId
              ORDER BY r.PortNumber", conn);

        cmd.Parameters.Add("@SessionId", SqlDbType.UniqueIdentifier).Value = sessionId;

        await using var reader = await cmd.ExecuteReaderAsync(ct);
        while (await reader.ReadAsync(ct))
        {
            results.Add(new CalibrationResult
            {
                PortNumber = reader.GetInt32(reader.GetOrdinal("PortNumber")),
                MeterSerialNumber = reader.GetString(reader.GetOrdinal("MeterSerial")),
                ErrorPercent = reader.GetDouble(reader.GetOrdinal("ErrorPercent")),
                Passed = reader.GetBoolean(reader.GetOrdinal("Passed")),
                TestedAt = reader.GetDateTimeOffset(reader.GetOrdinal("TestedAt")),
                BenchId = reader.GetString(reader.GetOrdinal("BenchId")),
                TestPoint = new TestPoint
                {
                    Voltage = reader.GetDouble(reader.GetOrdinal("Voltage")),
                    Current = reader.GetDouble(reader.GetOrdinal("Current")),
                    PowerFactor = reader.GetDouble(reader.GetOrdinal("PowerFactor"))
                }
            });
        }

        return results;
    }
}
```

---

## 10. SQL Server Schema

```sql
-- ============================================================
-- SCHEMA: MeterCalibrationDb
-- ============================================================

CREATE DATABASE MeterCalibrationDb;
GO
USE MeterCalibrationDb;
GO

-- Bench master
CREATE TABLE dbo.Bench (
    BenchId         NVARCHAR(50)    NOT NULL PRIMARY KEY,
    BenchName       NVARCHAR(100)   NOT NULL,
    Vendor          NVARCHAR(30)    NOT NULL,  -- ZERA, MTE, Calmet, Simulated...
    IpAddress       NVARCHAR(50)    NULL,
    TcpPort         INT             NULL,
    SerialPort      NVARCHAR(20)    NULL,
    BaudRate        INT             NULL,
    MaxPorts        INT             NOT NULL DEFAULT 48,
    IsActive        BIT             NOT NULL DEFAULT 1,
    CreatedAt       DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    UpdatedAt       DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET()
);

-- Port (physical position on bench)
CREATE TABLE dbo.BenchPort (
    PortId          BIGINT          NOT NULL IDENTITY PRIMARY KEY,
    BenchId         NVARCHAR(50)    NOT NULL REFERENCES dbo.Bench(BenchId),
    PortNumber      INT             NOT NULL,
    LastStatus      NVARCHAR(30)    NOT NULL DEFAULT 'Unknown',
    LastMeterSerial NVARCHAR(50)    NULL,
    CONSTRAINT UQ_BenchPort UNIQUE (BenchId, PortNumber)
);

-- Meter master (historical record of all meters tested)
CREATE TABLE dbo.Meter (
    MeterId         BIGINT          NOT NULL IDENTITY PRIMARY KEY,
    SerialNumber    NVARCHAR(50)    NOT NULL UNIQUE,
    MeterType       NVARCHAR(50)    NOT NULL,
    Manufacturer    NVARCHAR(100)   NULL,
    PulseConstant   FLOAT           NOT NULL DEFAULT 1000.0,  -- imp/kWh
    RegisteredAt    DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET()
);
CREATE INDEX IX_Meter_Serial ON dbo.Meter(SerialNumber);

-- Operator table
CREATE TABLE dbo.Operator (
    OperatorId      INT             NOT NULL IDENTITY PRIMARY KEY,
    Username        NVARCHAR(50)    NOT NULL UNIQUE,
    FullName        NVARCHAR(100)   NOT NULL,
    Role            NVARCHAR(30)    NOT NULL,
    IsActive        BIT             NOT NULL DEFAULT 1
);

-- Calibration profile
CREATE TABLE dbo.CalibrationProfile (
    ProfileId       INT             NOT NULL IDENTITY PRIMARY KEY,
    ProfileName     NVARCHAR(100)   NOT NULL,
    Voltage         FLOAT           NOT NULL,     -- V
    Current         FLOAT           NOT NULL,     -- A
    PowerFactor     FLOAT           NOT NULL DEFAULT 1.0,
    Frequency       FLOAT           NOT NULL DEFAULT 50.0,  -- Hz
    MaxErrorPct     FLOAT           NOT NULL DEFAULT 0.5,
    SampleCount     INT             NOT NULL DEFAULT 3,
    SampleIntervalMs INT            NOT NULL DEFAULT 5000,
    StabilizationMs  INT            NOT NULL DEFAULT 2000,
    IsActive        BIT             NOT NULL DEFAULT 1
);

-- Calibration session (one session per bench run)
CREATE TABLE dbo.CalibrationSession (
    SessionId       UNIQUEIDENTIFIER NOT NULL PRIMARY KEY DEFAULT NEWSEQUENTIALID(),
    BenchId         NVARCHAR(50)    NOT NULL REFERENCES dbo.Bench(BenchId),
    ProfileId       INT             NOT NULL REFERENCES dbo.CalibrationProfile(ProfileId),
    OperatorId      INT             NOT NULL REFERENCES dbo.Operator(OperatorId),
    Status          NVARCHAR(30)    NOT NULL DEFAULT 'Initializing',
    StartedAt       DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    CompletedAt     DATETIMEOFFSET  NULL,
    TotalMeters     INT             NULL,
    PassedMeters    INT             NULL,
    FailedMeters    INT             NULL,
    Notes           NVARCHAR(500)   NULL
);
CREATE INDEX IX_Session_BenchId    ON dbo.CalibrationSession(BenchId);
CREATE INDEX IX_Session_StartedAt  ON dbo.CalibrationSession(StartedAt DESC);
CREATE INDEX IX_Session_OperatorId ON dbo.CalibrationSession(OperatorId);

-- Individual meter calibration result
CREATE TABLE dbo.CalibrationResult (
    ResultId        BIGINT          NOT NULL IDENTITY PRIMARY KEY,
    SessionId       UNIQUEIDENTIFIER NOT NULL REFERENCES dbo.CalibrationSession(SessionId),
    PortNumber      INT             NOT NULL,
    MeterSerial     NVARCHAR(50)    NOT NULL,
    ErrorPercent    FLOAT           NOT NULL,
    Passed          BIT             NOT NULL,
    TestedAt        DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    TestPointVoltage FLOAT          NOT NULL,
    TestPointCurrent FLOAT          NOT NULL,
    TestPointPF     FLOAT           NOT NULL,
    BenchId         NVARCHAR(50)    NOT NULL,
    Notes           NVARCHAR(200)   NULL
);
CREATE INDEX IX_Result_SessionId   ON dbo.CalibrationResult(SessionId);
CREATE INDEX IX_Result_MeterSerial ON dbo.CalibrationResult(MeterSerial);
CREATE INDEX IX_Result_TestedAt    ON dbo.CalibrationResult(TestedAt DESC);

-- Communication log (every frame sent/received)
CREATE TABLE dbo.CommunicationLog (
    LogId           BIGINT          NOT NULL IDENTITY PRIMARY KEY,
    SessionId       UNIQUEIDENTIFIER NULL,
    BenchId         NVARCHAR(50)    NULL,
    PortNumber      INT             NULL,
    Timestamp       DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    Direction       NVARCHAR(10)    NOT NULL,  -- SEND / RECV / ERROR
    RawDataHex      NVARCHAR(MAX)   NULL,
    ParsedCommand   NVARCHAR(100)   NULL,
    ErrorMessage    NVARCHAR(500)   NULL,
    RoundTripMs     INT             NULL
);
CREATE INDEX IX_CommLog_SessionId  ON dbo.CommunicationLog(SessionId);
CREATE INDEX IX_CommLog_Timestamp  ON dbo.CommunicationLog(Timestamp DESC);

-- Audit log (operator actions)
CREATE TABLE dbo.AuditLog (
    AuditId         BIGINT          NOT NULL IDENTITY PRIMARY KEY,
    OperatorId      INT             NOT NULL REFERENCES dbo.Operator(OperatorId),
    Action          NVARCHAR(100)   NOT NULL,
    EntityType      NVARCHAR(50)    NULL,
    EntityId        NVARCHAR(100)   NULL,
    OldValue        NVARCHAR(MAX)   NULL,
    NewValue        NVARCHAR(MAX)   NULL,
    Timestamp       DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET(),
    IpAddress       NVARCHAR(50)    NULL
);
CREATE INDEX IX_Audit_OperatorId ON dbo.AuditLog(OperatorId);
CREATE INDEX IX_Audit_Timestamp  ON dbo.AuditLog(Timestamp DESC);

-- Error log
CREATE TABLE dbo.ErrorLog (
    ErrorId         BIGINT          NOT NULL IDENTITY PRIMARY KEY,
    SessionId       UNIQUEIDENTIFIER NULL,
    BenchId         NVARCHAR(50)    NULL,
    Severity        NVARCHAR(20)    NOT NULL,  -- Info/Warning/Error/Critical
    Category        NVARCHAR(50)    NULL,
    Message         NVARCHAR(MAX)   NOT NULL,
    ExceptionType   NVARCHAR(200)   NULL,
    StackTrace      NVARCHAR(MAX)   NULL,
    CorrelationId   NVARCHAR(50)    NULL,
    Timestamp       DATETIMEOFFSET  NOT NULL DEFAULT SYSDATETIMEOFFSET()
);
CREATE INDEX IX_Error_Timestamp ON dbo.ErrorLog(Timestamp DESC);
CREATE INDEX IX_Error_CorrelId  ON dbo.ErrorLog(CorrelationId);

-- ============================================================
-- STORED PROCEDURES
-- ============================================================

CREATE OR ALTER PROCEDURE sp_InsertCalibrationResult
    @SessionId      UNIQUEIDENTIFIER,
    @PortNumber     INT,
    @MeterSerial    NVARCHAR(50),
    @ErrorPercent   FLOAT,
    @Passed         BIT,
    @TestedAt       DATETIMEOFFSET,
    @TestPointVoltage FLOAT,
    @TestPointCurrent FLOAT,
    @TestPointPF    FLOAT,
    @BenchId        NVARCHAR(50)
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO dbo.CalibrationResult
        (SessionId, PortNumber, MeterSerial, ErrorPercent, Passed,
         TestedAt, TestPointVoltage, TestPointCurrent, TestPointPF, BenchId)
    VALUES
        (@SessionId, @PortNumber, @MeterSerial, @ErrorPercent, @Passed,
         @TestedAt, @TestPointVoltage, @TestPointCurrent, @TestPointPF, @BenchId);
END;
GO

CREATE OR ALTER PROCEDURE sp_GetSessionSummary
    @SessionId UNIQUEIDENTIFIER
AS
BEGIN
    SET NOCOUNT ON;
    SELECT
        s.SessionId,
        s.BenchId,
        s.Status,
        s.StartedAt,
        s.CompletedAt,
        s.TotalMeters,
        s.PassedMeters,
        s.FailedMeters,
        COUNT(r.ResultId)               AS ResultCount,
        AVG(ABS(r.ErrorPercent))        AS AvgAbsError,
        MAX(ABS(r.ErrorPercent))        AS MaxAbsError,
        SUM(CASE WHEN r.Passed = 1 THEN 1 ELSE 0 END) AS PassCount
    FROM dbo.CalibrationSession s
    LEFT JOIN dbo.CalibrationResult r ON r.SessionId = s.SessionId
    WHERE s.SessionId = @SessionId
    GROUP BY s.SessionId, s.BenchId, s.Status, s.StartedAt,
             s.CompletedAt, s.TotalMeters, s.PassedMeters, s.FailedMeters;
END;
GO
```

---

## 11. WPF MVVM UI Architecture

```csharp
// ============================================================
// FILE: UI/ViewModels/MainDashboardViewModel.cs
// ============================================================
namespace MeterCalibration.UI.ViewModels;

public sealed class MainDashboardViewModel : ObservableObject
{
    private readonly CalibrationOrchestrator _orchestrator;
    private readonly BenchPluginLoader _pluginLoader;
    private CancellationTokenSource? _sessionCts;

    public ObservableCollection<BenchPanelViewModel> Benches { get; } = new();
    public ObservableCollection<CommunicationLogEntry> CommunicationLog { get; } = new();

    private string _statusMessage = "Ready";
    public string StatusMessage
    {
        get => _statusMessage;
        set => SetProperty(ref _statusMessage, value);
    }

    private double _overallProgress;
    public double OverallProgress
    {
        get => _overallProgress;
        set => SetProperty(ref _overallProgress, value);
    }

    private bool _isRunning;
    public bool IsRunning
    {
        get => _isRunning;
        set
        {
            SetProperty(ref _isRunning, value);
            StartCommand.NotifyCanExecuteChanged();
            StopCommand.NotifyCanExecuteChanged();
        }
    }

    public AsyncRelayCommand StartCommand { get; }
    public RelayCommand StopCommand { get; }
    public RelayCommand<string> SwitchModeCommand { get; }

    public MainDashboardViewModel(CalibrationOrchestrator orchestrator, BenchPluginLoader loader)
    {
        _orchestrator = orchestrator;
        _pluginLoader = loader;

        StartCommand = new AsyncRelayCommand(StartCalibrationAsync,
            () => !IsRunning);
        StopCommand = new RelayCommand(StopCalibration,
            () => IsRunning);
        SwitchModeCommand = new RelayCommand<string>(SwitchMode);
    }

    private async Task StartCalibrationAsync()
    {
        IsRunning = true;
        _sessionCts = new CancellationTokenSource();

        var request = new CalibrationSessionRequest
        {
            BenchId = SelectedBench.BenchId,
            Vendor = SelectedBench.Vendor,
            ProfileId = SelectedProfileId,
            OperatorId = CurrentOperator.OperatorId,
            ConnectionConfig = SelectedBench.GetConnectionParameters()
        };

        var progress = new Progress<SessionProgress>(p =>
        {
            // Always marshal to UI thread
            App.Current.Dispatcher.Invoke(() =>
            {
                StatusMessage = p.Phase;
                if (p.TotalCount > 0)
                    OverallProgress = (double)p.CompletedCount / p.TotalCount * 100.0;

                // Update individual meter card
                if (p.CompletedCount > 0)
                    UpdateMeterStatus(p);
            });
        });

        try
        {
            var summary = await _orchestrator.ExecuteSessionAsync(request, progress, _sessionCts.Token);
            StatusMessage = $"Complete: {summary.Passed} PASS / {summary.Failed} FAIL";
        }
        catch (OperationCanceledException)
        {
            StatusMessage = "Calibration stopped by operator";
        }
        finally
        {
            IsRunning = false;
            _sessionCts.Dispose();
        }
    }

    private void StopCalibration()
    {
        _sessionCts?.Cancel();
    }

    private void SwitchMode(string? mode)
    {
        // "Simulation" or "Real"
        // Reregisters DI container — see DependencyContainer.cs
    }

    private void UpdateMeterStatus(SessionProgress p) { /* update VM grid */ }
}

// ============================================================
// FILE: UI/Bootstrap/DependencyContainer.cs
// ============================================================
public static class DependencyContainer
{
    public static IServiceProvider BuildServices(ApplicationMode mode)
    {
        var services = new ServiceCollection();

        // Infrastructure
        var connStr = ConfigurationManager.ConnectionStrings["MeterCalibrationDb"].ConnectionString;
        services.AddSingleton(new SqlConnectionFactory(connStr));

        // Repositories
        services.AddSingleton<CalibrationSessionRepository>();
        services.AddSingleton<CalibrationResultRepository>();
        services.AddSingleton<CommunicationLogRepository>();

        // Logging
        services.AddSingleton<ICalibrationLogger, CalibrationLogger>();

        // Plugin system
        var pluginDir = Path.Combine(AppContext.BaseDirectory, "BenchAdapters");
        services.AddSingleton(sp =>
        {
            var loader = new BenchPluginLoader(pluginDir, sp.GetRequiredService<ICalibrationLogger>());
            loader.LoadAllPlugins();
            return loader;
        });

        // Calibration engine
        services.AddSingleton<ErrorCalculator>();
        services.AddSingleton<ProfileManager>();
        services.AddSingleton<ParallelCalibrationRunnerFactory>();
        services.AddSingleton<CalibrationOrchestrator>();

        // === MODE-SPECIFIC REGISTRATION ===
        if (mode == ApplicationMode.Simulation)
        {
            // Simulator subsystem
            var simConfig = VirtualBenchConfiguration.Default48Port();
            services.AddSingleton(simConfig);
            services.AddSingleton<VirtualMeterRegistry>();
            services.AddSingleton<FakeProtocolEngine>();
            services.AddSingleton<ErrorSimulator>();
            services.AddSingleton<CommunicationDelaySimulator>();
            services.AddSingleton<VirtualBenchServer>();

            // Start the server as a hosted background service
            services.AddHostedService<VirtualBenchHostedService>();
        }

        // ViewModels
        services.AddTransient<MainDashboardViewModel>();
        services.AddTransient<BenchPanelViewModel>();

        return services.BuildServiceProvider();
    }
}
```

---

## 12. Error Handling & Resiliency

```csharp
// ============================================================
// FILE: Communication/Retry/CircuitBreaker.cs
// ============================================================
namespace MeterCalibration.Communication.Retry;

/// <summary>
/// Three-state circuit breaker: Closed (normal) → Open (failing) → HalfOpen (testing).
/// Prevents cascading failures when a bench is unresponsive.
/// Opens after N consecutive failures. Resets after cooldown period.
/// </summary>
public sealed class CircuitBreaker
{
    private readonly int _failureThreshold;
    private readonly TimeSpan _cooldownPeriod;
    private readonly object _lock = new();

    private CircuitState _state = CircuitState.Closed;
    private int _consecutiveFailures;
    private DateTimeOffset _openedAt;

    public CircuitBreaker(int failureThreshold = 5,
                          TimeSpan? cooldownPeriod = null)
    {
        _failureThreshold = failureThreshold;
        _cooldownPeriod = cooldownPeriod ?? TimeSpan.FromSeconds(30);
    }

    public CircuitState State
    {
        get
        {
            lock (_lock)
            {
                if (_state == CircuitState.Open &&
                    DateTimeOffset.UtcNow - _openedAt >= _cooldownPeriod)
                {
                    _state = CircuitState.HalfOpen;
                }
                return _state;
            }
        }
    }

    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation, CancellationToken ct)
    {
        if (State == CircuitState.Open)
            throw new CircuitBreakerOpenException(
                $"Circuit is open. Cooldown: {_cooldownPeriod}. Opened at: {_openedAt}");

        try
        {
            var result = await operation();
            OnSuccess();
            return result;
        }
        catch (OperationCanceledException) { throw; }
        catch (Exception ex)
        {
            OnFailure(ex);
            throw;
        }
    }

    private void OnSuccess()
    {
        lock (_lock)
        {
            _consecutiveFailures = 0;
            _state = CircuitState.Closed;
        }
    }

    private void OnFailure(Exception ex)
    {
        lock (_lock)
        {
            _consecutiveFailures++;
            if (_consecutiveFailures >= _failureThreshold)
            {
                _state = CircuitState.Open;
                _openedAt = DateTimeOffset.UtcNow;
            }
        }
    }
}

public enum CircuitState { Closed, Open, HalfOpen }
```

---

## 13. Logging & Audit System

```csharp
// ============================================================
// FILE: Logging/CalibrationLogger.cs
// ============================================================
namespace MeterCalibration.Logging;

/// <summary>
/// Structured logger that writes to:
///   1. SQL Server ErrorLog table (async, non-blocking)
///   2. Rolling file (text file, 10MB limit)
///   3. Debug output (in development)
///
/// Uses a Channel internally so logging never blocks the calibration thread.
/// </summary>
public sealed class CalibrationLogger : ICalibrationLogger, IAsyncDisposable
{
    private readonly ErrorLogRepository _repo;
    private readonly string _logDirectory;
    private readonly Channel<LogEntry> _logChannel;
    private readonly Task _processorTask;
    private readonly CancellationTokenSource _cts = new();

    // Per-session correlation ID for tracing request chains
    private readonly AsyncLocal<string?> _correlationId = new();

    public CalibrationLogger(ErrorLogRepository repo, string logDirectory)
    {
        _repo = repo;
        _logDirectory = logDirectory;
        _logChannel = Channel.CreateBounded<LogEntry>(new BoundedChannelOptions(10_000)
        {
            FullMode = BoundedChannelFullMode.DropOldest // Never block calibration for logging
        });
        _processorTask = Task.Run(() => ProcessLogsAsync(_cts.Token));
    }

    public IDisposable BeginScope(string operationName, string entityId)
    {
        var previous = _correlationId.Value;
        _correlationId.Value = $"{operationName}:{entityId}:{Guid.NewGuid():N}";
        return new ScopeDisposable(() => _correlationId.Value = previous);
    }

    public void LogInfo(string template, params object?[] args) =>
        Enqueue(LogSeverity.Info, string.Format(template, args));

    public void LogWarning(string template, params object?[] args) =>
        Enqueue(LogSeverity.Warning, string.Format(template, args));

    public void LogError(Exception ex, string template, params object?[] args) =>
        Enqueue(LogSeverity.Error, string.Format(template, args), ex);

    private void Enqueue(LogSeverity severity, string message, Exception? ex = null)
    {
        var entry = new LogEntry
        {
            Severity = severity,
            Message = message,
            ExceptionType = ex?.GetType().Name,
            StackTrace = ex?.StackTrace,
            CorrelationId = _correlationId.Value,
            Timestamp = DateTimeOffset.UtcNow
        };

        // Non-blocking — if channel is full, DropOldest silently drops the entry
        _logChannel.Writer.TryWrite(entry);

        // Also write to Debug immediately (no async needed)
        System.Diagnostics.Debug.WriteLine(
            $"[{entry.Timestamp:HH:mm:ss.fff}] [{severity}] [{entry.CorrelationId}] {message}");
    }

    private async Task ProcessLogsAsync(CancellationToken ct)
    {
        await foreach (var entry in _logChannel.Reader.ReadAllAsync(ct))
        {
            try
            {
                // Write to file
                await WriteToFileAsync(entry);

                // Write to DB only for Warning+ (don't flood DB with Info)
                if (entry.Severity >= LogSeverity.Warning)
                    await _repo.InsertAsync(entry, ct);
            }
            catch { /* Log processor must never throw */ }
        }
    }

    private async Task WriteToFileAsync(LogEntry entry)
    {
        var logFile = Path.Combine(_logDirectory,
            $"CalibrationLog_{DateTimeOffset.UtcNow:yyyyMMdd}.log");

        var line = $"{entry.Timestamp:yyyy-MM-dd HH:mm:ss.fff} " +
                   $"[{entry.Severity,-8}] " +
                   $"[{entry.CorrelationId ?? "no-correlation"}] " +
                   $"{entry.Message}";

        if (entry.ExceptionType is not null)
            line += $"\n  Exception: {entry.ExceptionType}\n  {entry.StackTrace}";

        await File.AppendAllTextAsync(logFile, line + "\n");
    }

    public async ValueTask DisposeAsync()
    {
        _logChannel.Writer.Complete();
        _cts.Cancel();
        await _processorTask;
        _cts.Dispose();
    }
}
```

---

## 14. Real vs Simulation Mode Switching

```csharp
// ============================================================
// FILE: UI/App.xaml.cs
// ============================================================
public partial class App : Application
{
    private IServiceProvider? _services;
    private VirtualBenchServer? _simulatorServer;

    protected override async void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);

        // Read mode from app config (or let operator choose at startup dialog)
        var mode = ReadApplicationMode();

        _services = DependencyContainer.BuildServices(mode);

        if (mode == ApplicationMode.Simulation)
        {
            // Start the virtual bench server before showing UI
            var config = _services.GetRequiredService<VirtualBenchConfiguration>();
            _simulatorServer = _services.GetRequiredService<VirtualBenchServer>();
            await _simulatorServer.StartAsync();
        }

        var mainWindow = new MainDashboard(_services.GetRequiredService<MainDashboardViewModel>());
        mainWindow.Show();
    }

    protected override async void OnExit(ExitEventArgs e)
    {
        if (_simulatorServer is not null)
            await _simulatorServer.DisposeAsync();
        base.OnExit(e);
    }

    private ApplicationMode ReadApplicationMode()
    {
        var mode = ConfigurationManager.AppSettings["ApplicationMode"];
        return mode == "Simulation" ? ApplicationMode.Simulation : ApplicationMode.Real;
    }
}

// App.config excerpt:
// <appSettings>
//   <add key="ApplicationMode" value="Simulation"/>
//   <!-- Change to "Real" for production hardware -->
// </appSettings>
```

---

## 15. Real Bench Protocol Deep Dive

### Packet Structure Examples

```
┌─────────────────────────────────────────────────────────────────────────┐
│ ZERA BENCH TCP FRAME (Simulated ASCII-over-TCP)                         │
├─────┬────────────────────────────────────┬──────┬──────────────────┬────┤
│ STX │ CMD_ID(8) | TYPE(3) | PORT(2) | DATA │ ETX  │   LRC (1 byte)  │    │
│ 02h │ "A1B2C3D4" "SCP" "48" "..." │ 03h  │   xx                │    │
└─────┴────────────────────────────────────┴──────┴──────────────────┴────┘

ZERA Read Pulses Command (hex bytes):
02 41 31 42 32 43 33 44 34 52 50 4C 30 32 35 03 [LRC]
│  │─────────────────│ │────────│ │─────│ │      │
│  CommandId (ASCII) │ "RPL"   │ Port  │ ETX   LRC
STX                             "025"

ZERA ACK Response:
02 41 31 42 32 43 33 44 34 41 43 4B 30 30 30 30 30 30 30 35 31 32 33 03 [LRC]
│  │─────────────────│ │────────│ │─────────────────────│ │
│  CommandId         │ "ACK"   │ Pulse count (ASCII)    │ ETX
STX

────────────────────────────────────────────────────────────────────────────

MTE BENCH (Binary Modbus-like over TCP, port 502):
┌────────┬────────────┬──────┬──────┬────────┬────────┐
│TxnId(2)│Protocol(2) │Len(2)│Unit(1)│Func(1) │Data(n) │
│ 00 01  │ 00 00      │00 06 │ 01    │ 03     │...     │
└────────┴────────────┴──────┴──────┴────────┴────────┘
Function 03 = Read Holding Registers
Registers 40001+ = Pulse counters per port

MTE Read Pulses Request for Port 5:
  00 01 00 00 00 06 01 03 13 88 00 02
  │─────│ │─────│ │─────│ │  │  │─────│ │─────│
  TxnId  Protocol  Len   Unit Func  StartReg  NumReg
                               (0x13 0x88 = 5000 = port 5 register base)

MTE ACK Response:
  00 01 00 00 00 07 01 03 04 00 00 1F 40
  │─────│              │  │  │  │─────────────│
  TxnId              Unit Func ByteCount  Data(2 regs = 4 bytes = pulse count)
  0x1F40 = 8000 pulses
```

### CRC / LRC Computation

```csharp
// ZERA uses LRC (Longitudinal Redundancy Check) — sum of bytes, two's complement
public static byte ComputeZeraLrc(ReadOnlySpan<byte> data)
{
    byte sum = 0;
    foreach (var b in data) sum += b;
    return (byte)(~sum + 1); // Two's complement
}

// MTE Modbus TCP uses CRC16 on RTU layer (TCP adds its own integrity)
public static ushort ComputeModbusCrc16(ReadOnlySpan<byte> data)
{
    ushort crc = 0xFFFF;
    foreach (var b in data)
    {
        crc ^= b;
        for (int i = 0; i < 8; i++)
        {
            if ((crc & 0x0001) != 0)
                crc = (ushort)((crc >> 1) ^ 0xA001);
            else
                crc >>= 1;
        }
    }
    return crc;
}

// Calmet uses CRC-8 Dallas/Maxim
public static byte ComputeCalmetCrc8(ReadOnlySpan<byte> data)
{
    byte crc = 0x00;
    foreach (var b in data)
    {
        crc ^= b;
        for (int i = 0; i < 8; i++)
            crc = (crc & 0x80) != 0 ? (byte)((crc << 1) ^ 0x31) : (byte)(crc << 1);
    }
    return crc;
}
```

---

## VirtualBenchConfiguration — 48 & 96 Port Presets

```csharp
public sealed class VirtualBenchConfiguration
{
    public int ListenPort { get; set; } = 8099;
    public int PortCount { get; set; } = 48;
    public int MaxConcurrentPortOperations { get; set; } = 8;
    public TimeSpan HeartbeatInterval { get; set; } = TimeSpan.FromSeconds(5);

    public SimulationDelayConfiguration Delays { get; set; } = new();
    public SimulationErrorConfiguration Errors { get; set; } = new();

    public static VirtualBenchConfiguration Default48Port() => new()
    {
        PortCount = 48,
        MaxConcurrentPortOperations = 8,
        Delays = new SimulationDelayConfiguration
        {
            ScanDelayMs = 200,
            TestPointDelayMs = 150,
            ReadDelayMs = 80,
            AuthDelayMs = 100,
            DefaultDelayMs = 50,
            JitterFactorMs = 30,
            SlowResponseProbability = 0.05,
            SlowResponseExtraMs = 500
        },
        Errors = new SimulationErrorConfiguration
        {
            ErrorsEnabled = true,
            TimeoutProbability = 0.02,      // 2% timeout rate
            NackProbability = 0.01,         // 1% NACK
            PacketCorruptionProbability = 0.005  // 0.5% corruption
        }
    };

    public static VirtualBenchConfiguration Default96Port() => new()
    {
        PortCount = 96,
        MaxConcurrentPortOperations = 16,
        Delays = new SimulationDelayConfiguration
        {
            ScanDelayMs = 350,
            TestPointDelayMs = 200,
            ReadDelayMs = 100,
            AuthDelayMs = 150,
            DefaultDelayMs = 60,
            JitterFactorMs = 50,
            SlowResponseProbability = 0.08,
            SlowResponseExtraMs = 800
        },
        Errors = new SimulationErrorConfiguration
        {
            ErrorsEnabled = true,
            TimeoutProbability = 0.03,
            NackProbability = 0.015,
            PacketCorruptionProbability = 0.007
        }
    };

    public static VirtualBenchConfiguration HighFailureScenario() => new()
    {
        PortCount = 48,
        MaxConcurrentPortOperations = 4,
        Delays = new SimulationDelayConfiguration
        {
            ReadDelayMs = 500,
            JitterFactorMs = 400,
            SlowResponseProbability = 0.30,
            SlowResponseExtraMs = 3000
        },
        Errors = new SimulationErrorConfiguration
        {
            ErrorsEnabled = true,
            TimeoutProbability = 0.20,      // 20% failure — stress test mode
            NackProbability = 0.10,
            PacketCorruptionProbability = 0.05
        }
    };
}
```

---

## Quick-Reference: Threading Decision Map

```
Calibration Start
│
├─► Task.Run(CalibrationOrchestrator.ExecuteSessionAsync)  [ThreadPool thread, async]
│     │
│     ├─► IBenchConnector.ConnectAsync()         [awaits socket I/O, no thread blocked]
│     ├─► IBenchConnector.ScanPortsAsync()       [awaits TCP response]
│     │
│     └─► ParallelCalibrationRunner.RunBatchAsync()
│           │
│           ├─► Channel<BenchPort>               [producer fills all ports]
│           │
│           ├─► Worker Task 1 ──► SemaphoreSlim.WaitAsync()  ─► TCP command/response
│           ├─► Worker Task 2 ──► SemaphoreSlim.WaitAsync()  ─► TCP command/response
│           ├─► Worker Task 3 ──► (waiting for semaphore slot)
│           ├─► Worker Task 4 ──► (waiting for semaphore slot)
│           └─► Worker Task N ──► (waiting for semaphore slot)
│
└─► Progress<T>.Report(...)  ──► Dispatcher.Invoke()  ──► UI Thread (WPF)

Key: "awaits" = no thread consumed, ThreadPool thread released back to pool.
     SemaphoreSlim limits = N concurrent TCP operations regardless of worker count.
     UI never blocked — all calibration is off UI thread.
```

---

## Summary: How Production Calibration Companies Build This

Large utility meter calibration labs (processing 500–5000 meters/day) run software architecturally identical to this design:

**Separation of concerns is absolute.** The calibration math, database, and UI know nothing about whether ZERA or MTE hardware is attached. Vendor adapters are swapped at startup configuration — the lab buys a new bench, gets a new DLL, drops it in the adapter folder.

**The simulator is a first-class citizen.** Development and QA teams run entirely in simulation mode. Hardware testing happens only in final integration. This dramatically reduces development cycle time.

**Concurrency is the product.** A 96-meter bench running serially would take 96× the time. The SemaphoreSlim-bounded parallel runner is what makes commercial throughput achievable. The magic number (max concurrent comms) is empirically determined per bench vendor and encoded in configuration.

**ADO.NET bulk insert is non-negotiable.** SqlBulkCopy for batch results, stored procedures for transactional single operations. No ORM overhead in the hot path.

**The communication engine is zero-copy where possible.** `ReadOnlySpan<byte>` for CRC validation, `Memory<T>` for socket I/O. Frame parsing avoids allocations in the read loop.

**Retry, circuit breaker, and isolation are layered.** A single offline meter does not abort the batch. A malfunctioning bench triggers circuit breaker and is isolated while other benches continue.
