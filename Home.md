Here's the documentation in plain markdown format:

# Elite Info Panel Documentation

## Table of Contents
- [[Overview](https://claude.ai/chat/8fd57b50-7916-4539-818d-6dddc59ac936#overview)](#overview)
- [[Project Structure](https://claude.ai/chat/8fd57b50-7916-4539-818d-6dddc59ac936#project-structure)](#project-structure)
- [[Core Components](https://claude.ai/chat/8fd57b50-7916-4539-818d-6dddc59ac936#core-components)](#core-components)
- [[Data Flow](https://claude.ai/chat/8fd57b50-7916-4539-818d-6dddc59ac936#data-flow)](#data-flow)
- [[User Interface](https://claude.ai/chat/8fd57b50-7916-4539-818d-6dddc59ac936#user-interface)](#user-interface)
- [[Key Features](https://claude.ai/chat/8fd57b50-7916-4539-818d-6dddc59ac936#key-features)](#key-features)
- [[Technical Implementation](https://claude.ai/chat/8fd57b50-7916-4539-818d-6dddc59ac936#technical-implementation)](#technical-implementation)

## Overview

Elite Info Panel is a WPF .NET application that displays real-time game information from Elite Dangerous. It monitors the game's status files and journal entries to provide a customizable overlay with critical information such as ship status, cargo contents, navigation routes, and more.

The application follows the MVVM (Model-View-ViewModel) architectural pattern and uses MaterialDesignThemes for UI elements. It's designed to be displayed on a secondary monitor while playing Elite Dangerous, offering at-a-glance information that complements the in-game UI.

## Project Structure

The project is structured into several key areas:

### Core Namespace
Contains the fundamental data models that represent game state:
- `StatusJson.cs` - Represents the game's status file with ship state flags
- `LoadoutJson.cs` - Ship loadout information
- `CargoJson.cs` - Cargo inventory
- `BackpackJson.cs` - On-foot inventory
- `NavRoute.cs` - Navigation route data
- `FCMaterialsJson.cs` - Fleet Carrier materials
- `JournalEntry.cs` - Journal event data
- `GameStateService.cs` - Central service that monitors game files and maintains state

### Controls Namespace
Custom WPF user controls for the different information panels:
- `SummaryCard.xaml` - Displays commander, ship, balance information
- `CargoCard.xaml` - Shows cargo contents
- `BackpackCard.xaml` - Displays on-foot inventory
- `RouteCard.xaml` - Navigation route information
- `ModulesCard.xaml` - Ship module health and status
- `FlagsCard.xaml` - Status flags indicator

### ViewModels Namespace
MVVM ViewModels that provide data binding for the UI:
- `MainViewModel.cs` - Controls overall application state
- `SummaryViewModel.cs` - Data for summary information
- `CargoViewModel.cs` - Cargo inventory data
- `BackpackViewModel.cs` - On-foot inventory data
- `RouteViewModel.cs` - Navigation data
- `ModulesViewModel.cs` - Ship modules data
- `FlagsViewModel.cs` - Status flags data
- `CardViewModel.cs` - Base class for panel ViewModels
- `ViewModelBase.cs` - Base implementation of INotifyPropertyChanged

### Util Namespace
Utility classes for various functions:
- `ModuleNameMapper.cs` - Maps internal module names to friendly names
- `CommodityMapper.cs` - Maps commodity IDs to display names
- `EliteDangerousPaths.cs` - Gets game path information
- `ShipNameHelper.cs` - Maps ship IDs to display names
- `SettingsManager.cs` - Manages application settings
- `SyntheticFlags.cs` - Custom status flags not in the game data
- `LoggingConfig.cs` - Configures application logging

### Dialogs Namespace
Windows for user interaction:
- `SelectScreenDialog.xaml` - Dialog for selecting display monitor
- `OptionsWindow.xaml` - Configuration options

## Core Components

### GameStateService

The central component that monitors the Elite Dangerous game files and maintains the current state of the game. This service:

1. Watches for changes to key game files (`Status.json`, `NavRoute.json`, `Cargo.json`, etc.)
2. Parses the journal log files for specific events
3. Maintains a comprehensive state model of the player's current status
4. Raises events when state changes, allowing ViewModels to update

```csharp
// Core method for monitoring game files
private void LoadAllData()
{
    LoadStatusData();
    LoadNavRouteData();
    LoadCargoData();
    LoadBackpackData();
    LoadMaterialsData();
    // ...
}

// Journal processing to track game events
private async Task ProcessJournalAsync()
{
    // Read journal entries and update state accordingly
    // ...
}
```

### ViewModels

The ViewModels are responsible for transforming the raw game data into a format suitable for display:

- Each panel has its own ViewModel (e.g., `SummaryViewModel`, `CargoViewModel`)
- All ViewModels subscribe to the `GameStateService.DataUpdated` event
- ViewModels implement property change notification for data binding
- They filter and process data specifically for their UI needs

```csharp
// Example from SummaryViewModel.cs
private void UpdateSummary()
{
    // Update items based on game state
    if (!string.IsNullOrEmpty(_gameState.CommanderName))
    {
        Items.Add(new SummaryItemViewModel(
            "Commander",
            $"CMDR {_gameState.CommanderName}",
            Brushes.WhiteSmoke,
            PackIconKind.AccountCircle));
    }
    // ...
}
```

### MainViewModel

The `MainViewModel` orchestrates the entire application:

- Manages the visibility of all panels based on game state
- Handles the dynamic layout of cards in the UI
- Manages global UI states like loading screens and hyperspace jumps
- Provides commands for user interaction

```csharp
// Dynamic card layout generation
private void UpdateCardLayout()
{
    // Clear existing layout
    _mainGrid.ColumnDefinitions.Clear();
    
    // Get visible cards
    var visibleCards = // ...
    
    // Add column definitions
    // ...
    
    // Add cards to the grid
    // ...
}
```

## Data Flow

The data flow in the application follows this pattern:

1. **Game Files → GameStateService**
   - Files are monitored using `FileSystemWatcher`
   - `GameStateService` parses JSON data and maintains state
   - Journal entries are processed for events

2. **GameStateService → ViewModels**
   - `GameStateService` raises `DataUpdated` event
   - ViewModels subscribe to event and update their state
   - Property change notifications are raised

3. **ViewModels → Views**
   - WPF data binding updates UI controls automatically
   - Cards are dynamically added/removed based on visibility
   - Animations provided by MaterialDesignThemes

4. **User → ViewModels**
   - Commands handle user interaction
   - Settings are persisted using `SettingsManager`

## User Interface

The UI has several key components:

### Main Window
- Displays all information cards in a grid layout
- Shows overlay for hyperspace jumps and carrier jumps
- Includes floating options button and close button

### Information Cards
- **Summary Card**: Commander, ship, balance, and fuel information
- **Cargo Card**: Ship cargo inventory
- **Backpack Card**: On-foot inventory
- **Route Card**: Navigation route with system information
- **Modules Card**: Ship module status and health
- **Flags Card**: Status flags like shields, flight assist, etc.

### Options Dialog
- Allows selection of display settings
- Configure which flags and information to display
- Select which monitor to display the overlay on

## Key Features

### 1. Multi-Monitor Support
The application can be displayed on any connected monitor:

```csharp
// In MainWindow.xaml.cs
private void ApplyScreenBounds(Screen targetScreen)
{
    // Position window on selected screen
    Left = targetScreen.WpfBounds.Left;
    Top = targetScreen.WpfBounds.Top;
    Width = targetScreen.WpfBounds.Width;
    Height = targetScreen.WpfBounds.Height;
    // ...
}
```

### 2. Adaptive Layout
The UI dynamically adjusts based on game state:

```csharp
// In MainViewModel.cs
private void RefreshCardVisibility()
{
    // Calculate which cards should be visible based on game state
    bool shouldShowPanels = !IsHyperspaceJumping && (
        status.Flags.HasFlag(Flag.Docked) ||
        status.Flags.HasFlag(Flag.Supercruise) ||
        // ...
    );
    
    // Set visibility for each card
    // ...
    
    // Update layout
    UpdateCardLayout();
}
```

### 3. Fleet Carrier Jump Countdown
Shows a countdown timer for scheduled fleet carrier jumps:

```csharp
// In SummaryViewModel.cs
private void StartCarrierCountdown(TimeSpan initialCountdown, string destination)
{
    // Create or update countdown item
    _carrierCountdownItem = // ...
    
    // Start timer
    _carrierCountdownTimer = new DispatcherTimer
    {
        Interval = TimeSpan.FromSeconds(1)
    };
    _carrierCountdownTimer.Tick += // ...
    _carrierCountdownTimer.Start();
}
```

### 4. Hyperspace Jump Overlay
Displays an overlay during hyperspace jumps:

```csharp
// In MainWindow.xaml
<Grid Background="#DD000020"
      Visibility="{Binding IsHyperspaceJumping, Converter={StaticResource BoolToVis}}"
      HorizontalAlignment="Stretch"
      VerticalAlignment="Stretch"
      Panel.ZIndex="9998">
    <!-- Hyperspace jump overlay content -->
</Grid>
```

### 5. Module Health Monitoring
Displays ship modules with health status:

```csharp
// In ModulesViewModel.cs
public Brush HealthColor
{
    get
    {
        return Health < 0.7f ? Brushes.Red :
               Health < 0.95f ? Brushes.Orange :
               Brushes.White;
    }
}
```

## Technical Implementation

### Data Binding Optimization
The application uses several techniques to optimize data binding and reduce UI updates:

```csharp
// ViewModelBase.cs approach using deferred notifications
public class DeferredUpdate : IDisposable
{
    private readonly ViewModelBase _viewModel;
    private readonly bool _originalState;

    public DeferredUpdate(ViewModelBase viewModel)
    {
        _viewModel = viewModel;
        _originalState = _viewModel.IsSuppressingNotifications;
        _viewModel.IsSuppressingNotifications = true;
    }

    public void Dispose()
    {
        _viewModel.IsSuppressingNotifications = _originalState;
        // Raise notification for all properties if needed
        if (!_originalState)
        {
            _viewModel.RaisePropertyChangedForAll();
        }
    }
}
```

### Thread Safety
All UI updates are marshaled to the UI thread:

```csharp
// In ViewModelBase.cs
protected void RunOnUIThread(Action action)
{
    if (System.Windows.Threading.Dispatcher.CurrentDispatcher.CheckAccess())
    {
        // We're already on the UI thread
        action();
    }
    else
    {
        // We need to invoke the action on the UI thread
        System.Windows.Threading.Dispatcher.Invoke(action);
    }
}
```

### File Watching
Game files are watched for changes using `FileSystemWatcher`:

```csharp
// In GameStateService.cs
var watcher = new FileSystemWatcher(gamePath)
{
    NotifyFilter = NotifyFilters.LastWrite | NotifyFilters.Size,
    Filter = "*.*",
    EnableRaisingEvents = true,
    IncludeSubdirectories = false
};

watcher.Changed += (s, e) =>
{
    // Process file changes
    // ...
};
```

### Settings Persistence
Application settings are persisted using a JSON-based settings system:

```csharp
// In SettingsManager.cs
public static void Save(AppSettings settings)
{
    Directory.CreateDirectory(Path.GetDirectoryName(SettingsPath)!);
    string json = JsonSerializer.Serialize(settings, new JsonSerializerOptions { WriteIndented = true });
    File.WriteAllText(SettingsPath, json);
}
```

### JSON Deserialization
Game files are deserialized using System.Text.Json:

```csharp
// In GameStateService.cs
private T DeserializeJsonFile<T>(string filePath) where T : class
{
    // Retry logic for file access
    for (int attempt = 0; attempt < 5; attempt++)
    {
        try
        {
            // Open file with sharing for read
            using var stream = new FileStream(filePath, FileMode.Open, FileAccess.Read, FileShare.ReadWrite);
            // ...
            
            return JsonSerializer.Deserialize<T>(json, 
                new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
        }
        catch
        {
            // Retry handling
        }
    }
    
    return null;
}
```

### Animation
The application uses MaterialDesignThemes and custom animations:

```csharp
// In ModulesCard.xaml.cs
private async Task FadeAndSwap(Action updateAction)
{
    var fadeOut = new DoubleAnimation(1, 0, TimeSpan.FromMilliseconds(300));
    var fadeIn = new DoubleAnimation(0, 1, TimeSpan.FromMilliseconds(300));

    modulesContent.BeginAnimation(OpacityProperty, fadeOut);
    await Task.Delay(300);

    updateAction?.Invoke();

    modulesContent.BeginAnimation(OpacityProperty, fadeIn);
}
```

## Conclusion

Elite Info Panel is a sophisticated WPF application designed to enhance the Elite Dangerous gameplay experience by providing critical information at a glance. It demonstrates effective use of the MVVM pattern, real-time file monitoring, and dynamic UI generation to create a responsive and useful companion application.

The project shows good practices in:
- Clean separation of concerns (MVVM pattern)
- Reactive design (responding to file changes)
- Thread safety (UI thread marshaling)
- Error handling and logging
- Dynamic UI generation
- Settings persistence
- Performance optimization