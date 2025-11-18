# Orchestrator in Go

A distributed task orchestration system built in Go that manages the execution of containerized tasks across multiple worker nodes. Followed the book 'Orchestrator in Go'.

## Overview

This project implements a container orchestration system similar in concept to Kubernetes, but built from scratch in Go. It consists of three main components:

- **Manager**: Accepts task requests, schedules them onto workers, and monitors their health
- **Worker**: Executes containerized tasks and reports their status
- **Scheduler**: Implements scheduling algorithms to distribute tasks efficiently across workers

## Architecture

### Components

#### Manager (manager/manager.go)
- Accepts task requests from users via REST API
- Maintains task and event databases
- Schedules tasks onto available workers using pluggable schedulers
- Monitors task health and automatically restarts failed tasks (up to 3 attempts)
- Periodically collects worker statistics for scheduling decisions

#### Worker (worker/worker.go)
- Executes Docker containers as tasks
- Maintains a queue of tasks to process
- Reports task status and system statistics (CPU, memory, disk)
- Exposes statistics via REST API for the manager to make informed scheduling decisions
- Monitors running containers and marks them as failed if they stop unexpectedly

#### Task (task/task.go)
- Represents the smallest unit of work in the system
- Wraps Docker container lifecycle operations
- Supports state transitions: Pending → Scheduled → Running → Completed/Failed
- Includes health check endpoints for monitoring

#### Scheduler (scheduler/scheduler.go)
Two scheduling implementations are available:

- **RoundRobin**: Distributes tasks evenly across workers in a cyclic manner
- **EPVM (Entropy Per Vector of Metrics)**: Uses system metrics (CPU, memory, disk) to calculate a score for each worker and selects the one with the lowest cost

#### Storage (store/store.go)
- Abstracted storage layer supporting multiple implementations
- **InMemory**: Fast, suitable for development (data lost on restart)
- **BoltDB**: Persistent key-value store for production use
- Stores both tasks and task events for state tracking and recovery

## Features

- **Health Checking**: Periodic health checks with automatic task restart on failure
- **Persistent Storage**: Optional BoltDB backing for recovery after failures
- **System Metrics**: CPU, memory, and disk usage tracking on worker nodes
- **REST APIs**: Both manager and worker expose HTTP APIs for communication
- **CLI Interface**: Command-line tool for users to submit and monitor tasks

## Getting Started

### Prerequisites

- Go 1.24.1 or later
- Docker
- Make (optional)

### Running Locally

Start a worker:
```bash
go run main.go worker -H localhost -p 5556