# RobotInfinity 2025

FRC Team 2832 (Livonia Warriors) robot code for the 2025 season, built on WPILib + YAGSL swerve.

## Stack

- **WPILib 2025** / GradleRIO 2025.3.2, Java 17
- **YAGSL 2025.3.0** — swerve drive library
- **PathPlannerLib 2025.2.3** — autonomous routing (see [Known issues](#known-issues))
- **PhotonVision** — AprilTag vision
- **Phoenix 6** (25.2.2) / **Phoenix 5** (5.35.1) — CTRE motor controllers
- **REVLib 2025.0.2** — SparkMAX / NEO
- **ReduxLib**, **Studica**, **ThriftyLib**, **DogLog**, **maple-sim**

Drive base: **NEO swerve modules** — config in `src/main/deploy/swerve/neo/`.

## Robot specs

| | |
|---|---|
| Frame (bumper-to-bumper) | 0.9 m × 0.9 m (~35.4" × 35.4") |
| Mass (without battery) | ~21.6 kg (47.7 lb) |
| Wheel diameter | 4" (0.1016 m) |
| Drive ratio | 6.75:1 |
| Steering ratio | 21.428:1 (REV MAXSwerve 150/7:1 angle gearing) |
| Module offset from center | 6.375" (FL/FR/BL/BR symmetric) |
| Theoretical max speed | 4.42 m/s (14.5 ft/s) — `Constants.MAX_SPEED` |
| Configured runtime cap | **1.5 m/s** (snail mode: 0.3 m/s) |
| Max angular velocity | 2π rad/s |
| Loop time | 130 ms |

### Hardware

| Role | Component |
|---|---|
| IMU | CTRE Pigeon 2 (CAN ID 0) |
| Drive motors | REV NEO via SparkMAX (60 A limit) |
| Steering motors | REV NEO via SparkMAX (20 A limit) |
| Module absolute encoder | CTRE CANcoder |
| Drive PID | kP 0.00103 |
| Steering PID | kP 0.018 |
| Heading PID | kP 0.4, kD 0.01 |

## Build & deploy

The standard WPILib commands work from the repo root:

```powershell
# Build (uses the WPILib JDK 17 at C:\Users\Public\wpilib\2025\jdk on Windows)
./gradlew build

# Deploy to the connected roboRIO
./gradlew deploy

# Simulate on desktop
./gradlew simulateJava
```

Day-to-day, building/deploying through the WPILib VS Code extension (Ctrl+Shift+P → "WPILib: Build Robot Code" / "Deploy Robot Code") is the recommended workflow.

## Layout

```
src/main/java/frc/robot/
  Main.java                       # entry point
  Robot.java                      # top-level robot loop
  RobotContainer.java             # subsystems, bindings, autonomous chooser
  Constants.java                  # tunable constants (PIDs, deadbands, masses, etc.)
  commands/swervedrive/           # drive commands (absolute, snail-mode, auto-balance, etc.)
  subsystems/swervedrive/         # SwerveSubsystem + Vision

src/main/deploy/
  swerve/neo/                     # YAGSL config (modules, controller, physical props)
  pathplanner/                    # paths, autos, and PP settings

vendordeps/                       # vendor library JSON pointers
```

## Driver controls

Single Xbox controller on port 0. **Default drive mode is field-oriented with angular-velocity steering** (right stick rotates the robot rather than pointing it at a target heading).

| Input | Action |
|---|---|
| Left stick (Y / X) | Translate forward-back / left-right — scaled to 30% |
| Right stick X | Rotate (yaw rate) — scaled to 50% |
| Left trigger > 60% | **Snail mode** — caps speed at 20% while held |
| Left bumper | **X-lock** — pin wheels in an X pattern to resist pushes |
| A | Zero the gyro (sets current heading as field-forward) |
| Start / Back / Right bumper | Bound but currently no-op (placeholders) |

Test-mode bindings (`DriverStation.isTest()`) are all commented out — SysId routines, distance-drive, fake vision injection are available in `RobotContainer.configureBindings()` if you want to re-enable them.

## Known issues

### PathPlannerLib 2025.2.3 won't resolve from the upstream maven server

The vendor maven repo (`https://3015rangerrobotics.github.io/pathplannerlib/repo`) has been rolled forward to the 2026 season and **the 2025.x line of jars has been purged** — cloning this repo and running `./gradlew build` currently fails with:

```
Could not find PathplannerLib-java-2025.2.3.jar
(com.pathplanner.lib:PathplannerLib-java:2025.2.3)
```

Options to unblock the build:

1. Recover any `2025.x.x` PathplannerLib jar from another machine's Gradle cache (look under `~/.gradle/caches/modules-2/files-2.1/com.pathplanner.lib/`), drop it into a local maven repo, and point Gradle at it.
2. Upgrade the whole project to the 2026 season (WPILib + GradleRIO + every vendordep + PathPlannerLib 2026.x). The PathPlannerLib 2026.x API surface used by this repo (`new PathPlannerAuto(String)`, `new PIDConstants(double, double, double)`) is unchanged from 2025.2.3, but PathPlannerLib 2026.x is compiled against WPILib 2026, so it can't be mixed with WPILib 2025.

## TODOs / cleanup

Inline TODOs and disabled-but-checked-in scaffolding worth revisiting:

**From inline `// TODO` comments**
- `Constants.java:27` — `MAX_SPEED` is set to 14.5 ft/s but the runtime cap is `1.5 m/s` via `setMaximumAllowableSpeeds(...)` in the `SwerveSubsystem` constructor. The comment says "increase when ready" — needs reconciliation so there's one source of truth.
- `SwerveSubsystem.java:336` — angular-rotation scale in `driveCommand` is hard-coded to `1`; comment notes "increase this if want robot faster."
- `RobotContainer.java:141` — open question whether to swap the default drive command back to `driveFieldOrientedDirectAngle` (was changed away from it because of an older gyro).
- `RobotContainer.java:143` — turtle/snail mode trigger at `leftTrigger > 0.2` is commented out with note "method in command is not working"; the working snail-mode binding lives at `leftTrigger > 0.6`.

**Disabled / incomplete features still in the tree**
- **Autonomous is fully disabled.** `setupPathPlanner()`, the `SendableChooser<Command> autoChooser`, and `getAutonomousCommand()` are all commented out in `SwerveSubsystem` and `RobotContainer`. The robot will run nothing in auto until these are re-enabled.
- **PhotonVision is wired in but inactive.** `visionDriveTest = false`, `setupPhotonVision()` and the `Vision` field are commented out in `SwerveSubsystem`.
- **AprilTag field layout is from 2024 Crescendo**, not the 2025 Reefscape field — `SwerveSubsystem.java:74` loads `AprilTagFields.k2024Crescendo`. `getDistanceToSpeaker()` / `getSpeakerYaw()` will also need 2025-field equivalents (or removal).
- **Unused command instances.** `AbsoluteDriveAdv` (`closedAbsoluteDriveAdv`) and `driveFieldOrientedDirectAngle` are constructed in `RobotContainer` but never bound.
- **Multiple sources of truth for chassis geometry.** `pathplanner/settings.json` has `robotTrackwidth: 0.546` but its per-module `flModuleX/Y` values give `2 × 0.162 = 0.324`. Worth aligning before PathPlanner is re-enabled.

## License

WPILib BSD — see [WPILib-License.md](WPILib-License.md).
