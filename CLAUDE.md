# Safe Claude - Project Overview

## Purpose
Safe Claude is a Docker-based isolation wrapper for Claude Code that provides secure, multi-project container environments. It enables developers to run Claude Code in isolated containers while maintaining project-specific state and sharing common configuration.

## Core Architecture

### Multi-Project Container Model
The project implements a sophisticated container management system where:
- Each project directory gets its own isolated container named `claude-dev-{directory-name}`
- Containers persist between sessions (automatically start/stop)
- A single base image (`claude-dev`) is shared across all projects
- Container state can be committed back to the base image via `--save` flag

### Key Components

#### 1. **safe-claude (bash script)** - Main orchestration script
- **Location**: `/home/user/safe-claude/safe-claude`
- **Purpose**: Primary Docker container management and orchestration
- **Key Functions**:
  - `build_image_if_needed()`: Builds base Docker image on first run (lines 191-341)
  - `commit_container_state()`: Saves container modifications to base image (lines 112-127)
  - `save_claude_json()`: Persists authentication across sessions (lines 66-86)
  - `restore_claude_json()`: Restores saved authentication (lines 89-109)
  - `remove_all()`: Cleanup with granular control (lines 132-164)

#### 2. **bin/safe-claude.js** - NPM wrapper
- **Location**: `/home/user/safe-claude/bin/safe-claude.js`
- **Purpose**: Node.js entry point for npm package
- **Implementation**: Simple spawn wrapper that delegates to bash script while preserving interactivity

#### 3. **scripts/postinstall.js** - Setup automation
- **Location**: `/home/user/safe-claude/scripts/postinstall.js`
- **Purpose**: Post-installation validation and setup
- **Features**:
  - Docker availability check
  - Script permission setup (chmod 755)
  - Installation type detection (global vs local)
  - User guidance for next steps

## Intelligent Design Decisions

### 1. Authentication Persistence Strategy
The script implements a two-tier authentication system:

**Per-Container Config** (lines 66-109):
```bash
$HOME/.claude/container-configs/.claude.json.$container_name
```
- Each container's authentication is saved separately
- Automatically restored when container restarts
- Prevents credential conflicts between projects

**Image-Level Commit** (lines 112-127):
- `--save` commits entire container state to base image
- New containers inherit authentication from saved image
- Balances convenience with per-project isolation

### 2. Selective Volume Mounting
Smart mounting strategy (lines 358-371):
- **Project workspace**: `$CURRENT_DIR:/workspace/$DIR_NAME` - Full read/write
- **Shared commands**: `~/.claude/commands` - Shared across all projects
- **Shared agents**: `~/.claude/agents` - Global agent definitions
- **Shared skills**: `~/.claude/skills` - Global skills (Note: typo in line 365 - mounts agents instead of skills)
- **Global CLAUDE.md**: Mounted read-only - Consistent user instructions

**Why this matters**: Separates project-specific state from global configuration, enabling reusable workflows while maintaining isolation.

### 3. Container Lifecycle Management
Sophisticated state handling (lines 382-420):
```bash
# Check for stopped container and restart
# vs
# Create new container if none exists
```
- Containers persist with `--restart unless-stopped`
- Memory swap disabled (`--memory-swap=-1`) for performance
- Network host mode for simplified connectivity
- TTY detection for proper interactive mode

### 4. Dockerfile Design Patterns

**Base Image** (lines 200-315):
- Node 20 LTS as foundation
- Locale setup prioritized for internationalization
- Non-root user (`node`) with sudo access
- Pre-installed development toolchain:
  - Search: ripgrep, fd, fzf, ast-grep
  - Data: jq, yq
  - Version Control: git, gh, delta
  - Shell: zsh with oh-my-zsh + powerline10k
  - Utilities: tmux, vim, nano, tini

**Optimization Techniques**:
- Layer caching through strategic RUN ordering
- `--no-install-recommends` to minimize image size
- Cleanup after apt-get operations
- Global npm directory with proper permissions (lines 243-246)

**Init System**:
- Uses `tini` as PID 1 to handle zombie processes
- Container runs `sleep infinity` to stay alive
- Actual work happens via `docker exec`

### 5. Shell Environment Customization

**Aliases** (lines 301-303):
- `c` and `claude` → Auto-adds `--dangerously-skip-permissions` flag
- `nrd` → `npm run build` shortcut
- Custom scripts PATH: `~/scripts`

**History Persistence**:
- Bash history mounted from `/commandhistory`
- Survives container restarts
- PROMPT_COMMAND ensures continuous saving

## Package Distribution Strategy

### npm Package Structure
```
safe-claude/
├── bin/safe-claude.js      # Node wrapper
├── scripts/postinstall.js  # Setup automation
├── safe-claude             # Bash implementation
├── package.json            # Package metadata
└── README.md               # Documentation
```

**Key Design**:
- Bash script for Docker orchestration (cross-platform where Docker runs)
- Node.js wrapper for npm integration
- Post-install checks ensure working environment
- Supports both global and local installation

### Version Management
- Package version: 1.0.4 (package.json)
- Script version: 1.0.0 (safe-claude line 4)
- Claude Code version: Parameterized via `CLAUDE_CODE_VERSION` build arg (defaults to `latest`)

## Security Model

### Isolation Boundaries
1. **Container-level**: Each project in separate namespace
2. **Network**: Host networking (convenience over isolation)
3. **Filesystem**: Project workspace is the only writable mount
4. **User**: Non-root with sudo (development-friendly)

### Security Trade-offs
**Permissive by default** (suitable for development):
- `--dangerously-skip-permissions` auto-enabled
- Host network access
- Sudo without password

**Not intended for**:
- Production workloads
- Untrusted code execution
- Multi-tenant environments

## Configuration Management

### Build Context Strategy
- Creates temporary `.docker-build/` in project directory
- Generates Dockerfile on-the-fly
- Optional tmux-riffic integration (lines 318-326)
- Build artifacts preserved for debugging

### Environment Variables
- `ANTHROPIC_API_KEY`: Passed through if set
- `TERM` and `COLORTERM`: Terminal capability preservation
- `TZ`: Timezone support
- `DEVCONTAINER=true`: Environment identification

## Workflow Patterns

### First-Time Setup
1. Run `safe-claude` → Builds image, creates container
2. Inside container: `claude` → Authenticate
3. Exit and `safe-claude --save` → Persist auth to base image
4. Future projects inherit authentication

### Daily Development
1. `cd project-dir && safe-claude` → Drops into container shell
2. Run `claude` for AI assistance
3. Exit container (state persists)
4. Container auto-stops but preserves state

### Container Management
- `safe-claude --rm` → Remove current project container (preserves image)
- `safe-claude --rm --all` → Nuclear option (removes everything)
- `safe-claude --save` → Commit container state to base image

## Key Insights

### 1. State Management Philosophy
The project elegantly solves "where to persist state" through layered approach:
- **Base image**: Common tools and configuration
- **Container**: Project-specific state
- **Host mounts**: Shared configuration and commands
- **Saved configs**: Authentication credentials

### 2. NPM Integration Pattern
Demonstrates clean npm package design for bash tools:
- Node wrapper maintains npm ecosystem compatibility
- Bash script handles complex logic
- Post-install ensures prerequisites
- Works globally or locally

### 3. Container Reuse Strategy
Differs from typical "ephemeral container" pattern:
- Containers are named and persistent
- State accumulates (installed packages, configs)
- `--save` promotes container state to base image
- Balances reproducibility with convenience

### 4. Mount Strategy Evolution
Recent addition of CLAUDE.md support (commit 8b37273):
- Enables global user instructions
- Read-only mount prevents accidental modification
- Complements per-project configuration

### 5. Developer Experience Focus
Every design choice optimizes for friction reduction:
- Auto-restore authentication
- Pre-installed tools
- Convenient aliases
- Shell customization (zsh + powerline10k)
- History persistence
- Automatic container restart

## Potential Improvements

### Current Limitations
1. **Line 365 bug**: Skills mount points to agents directory instead of skills
2. **Version drift**: Bash script version (1.0.0) differs from package.json (1.0.4)
3. **Error handling**: Limited feedback when Docker isn't running
4. **Platform support**: macOS/Linux only (no Windows WSL testing mentioned)

### Enhancement Opportunities
1. **Health checks**: Verify Claude Code installation success
2. **Update mechanism**: Check for new Claude Code versions
3. **Container pruning**: Auto-cleanup old containers
4. **Resource limits**: Optional CPU/memory constraints
5. **Multi-architecture**: ARM64 support explicitly tested

## File Hierarchy Summary

```
/home/user/safe-claude/
├── safe-claude              # 421 lines - Main orchestration logic
├── bin/
│   └── safe-claude.js       # 36 lines - NPM entry point
├── scripts/
│   └── postinstall.js       # 50 lines - Installation setup
├── package.json             # Package metadata
├── README.md                # User documentation
└── LICENSE                  # MIT license
```

## Development Commands Reference

### Docker Operations
- Build image: Automatic on first run
- Container naming: `claude-dev-{directory-basename}`
- Image name: `claude-dev`
- Working directory: `/workspace/{directory-basename}`

### Authentication Persistence
- Container configs: `~/.claude/container-configs/.claude.json.$container_name`
- Automatically saved on `--rm` operations
- Restored on container creation

### Build Arguments
- `CLAUDE_CODE_VERSION`: Default "latest"
- `GIT_DELTA_VERSION`: 0.18.2
- `ZSH_IN_DOCKER_VERSION`: 1.2.0
- `TZ`: Timezone
- `USERNAME`: Default "node"

## Target Audience

**Primary**: Developers using Claude Code who want:
- Project isolation
- Consistent development environments
- Easy cleanup after experiments
- Protection for host system

**Secondary**: Teams sharing:
- Common Claude commands
- Agent configurations
- Development workflows

## Philosophy
Safe Claude embodies "isolation without friction" - providing Docker's security benefits while maintaining the seamless experience of native execution. The intelligent state management allows each project to feel independent while sharing common tooling and configuration.
