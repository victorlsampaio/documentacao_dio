# OpenAI Python Library - Comprehensive Documentation

## Table of Contents
- [Overview](#overview)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Authentication](#authentication)
- [API Usage](#api-usage)
  - [Responses API](#responses-api)
  - [Chat Completions API](#chat-completions-api)
  - [Vision API](#vision-api)
- [Async Usage](#async-usage)
- [Streaming](#streaming)
- [Realtime API (Beta)](#realtime-api-beta)
- [Error Handling](#error-handling)
- [Configuration](#configuration)
- [Advanced Features](#advanced-features)
- [Azure OpenAI](#azure-openai)
- [Best Practices](#best-practices)

## Overview

The OpenAI Python library provides convenient access to the OpenAI REST API from any Python 3.8+ application. It includes type definitions for all request parameters and response fields, and offers both synchronous and asynchronous clients powered by `httpx`.

**Key Features:**
- Type-safe requests and responses
- Synchronous and asynchronous clients
- Automatic pagination
- Streaming support
- Webhook verification
- Azure OpenAI support

## Installation

```bash
# Install from PyPI
pip install openai

# Install with aiohttp support for improved async performance
pip install openai[aiohttp]