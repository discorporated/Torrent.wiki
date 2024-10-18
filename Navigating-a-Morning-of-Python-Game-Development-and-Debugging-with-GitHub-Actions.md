This morning's development journey took me through a series of challenges while building a terminal-based Python game and configuring continuous integration using GitHub Actions. I hit various snags, ranging from testing failures to dependency management, but every obstacle was an opportunity to deepen my understanding of Python testing and automation.

Here’s a detailed walkthrough of the morning's developments and the lessons I learned along the way.

The Project: Terminal-Based Python Game
The primary goal of my project was to develop a turn-based terminal game where a player and an AI move around a 10x10 checkerboard. The game captures user inputs via the arrow keys for movement, and after the player moves, the AI makes a random move. The player can quit the game anytime by pressing "q". As part of a good development practice, I aimed to include automated tests for key functions, ensuring the project could be continuously validated.

The main components of my game included:

Player and AI movement: Moving within the 10x10 board.
Turn-based game loop: Where the player moves first, followed by the AI.
Keyboard inputs: Captured using the keyboard library.
Automated testing with pytest: Covering core functions like move_player(), move_ai(), and more.
The Morning’s Obstacles
1. Keyboard Library Challenges on macOS
I initially implemented the keyboard library to handle key presses. Unfortunately, while developing on macOS, I ran into the dreaded error:

vbnet
Copy code
OSError: Error 13 - Must be run as administrator
This error occurred because macOS restricts low-level system-wide keyboard hooks unless the script runs with administrative privileges. As a developer, running scripts with elevated permissions isn’t always ideal—especially when considering long-term automation.

Solution:
I found a workaround by switching to the pynput library, which captures keyboard inputs without needing administrator privileges on macOS. It seamlessly integrates and allows me to proceed with capturing key events in a way that works across platforms.

2. Dependency Management in GitHub Actions
As I was setting up continuous integration with GitHub Actions, I hit a pylint error:

go
Copy code
E0401: Unable to import 'keyboard' (import-error)
This error indicated that my GitHub Actions environment did not have the keyboard or pynput libraries installed. I quickly realized that for pylint and pytest to pass, I needed to explicitly install these dependencies during the CI process.

Solution:
I created a requirements.txt file in the root directory of my project, listing the required dependencies (keyboard and pytest in this case). I then updated my GitHub Actions workflow to install these dependencies before running tests or linting.

Here’s what the final workflow configuration looked like:

yaml
Copy code
name: Python application

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.x'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Lint with pylint
        run: |
          pip install pylint
          pylint test_app.py

      - name: Test with pytest
        run: |
          pip install pytest
          pytest
By storing the requirements.txt in the root directory and ensuring my CI pipeline included the proper dependency installation, I could resolve the pylint and pytest errors.

3. Handling Pytest and Monkeypatching Failures
One particular test that threw an exception involved mocking the os.get_terminal_size() function to simulate different terminal sizes. The failure message looked like this:

csharp
Copy code
E       AttributeError: 'tuple' object has no attribute 'lines'
This occurred because I had used a simple tuple to mock the os.terminal_size() object, but os.terminal_size() returns a special object with .lines and .columns attributes, not a plain tuple.

Solution:
I replaced the tuple with a namedtuple to properly mock the terminal_size object. Here’s how I refactored the test:

python
Copy code
from collections import namedtuple

def test_check_terminal_size(monkeypatch):
    """Test check_terminal_size to handle different terminal sizes."""

    # Create a mock terminal size class similar to os.terminal_size
    MockTerminalSize = namedtuple('terminal_size', ['columns', 'lines'])

    # Mock a terminal size that is too small
    def mock_small_terminal():
        return MockTerminalSize(columns=40, lines=20)  # Too small

    monkeypatch.setattr(os, 'get_terminal_size', mock_small_terminal)
    assert not check_terminal_size()  # Check for falsiness

    # Mock a terminal size that is large enough
    def mock_large_terminal():
        return MockTerminalSize(columns=80, lines=30)  # Large enough

    monkeypatch.setattr(os, 'get_terminal_size', mock_large_terminal)
    assert check_terminal_size()  # Check for truthiness
This fix enabled my test to pass and ensured that terminal size constraints were properly validated during the game setup.

Lessons Learned
1. Dependency Management Is Crucial for CI
Explicitly managing dependencies in a requirements.txt or similar format is vital for ensuring that continuous integration environments match local development environments. Without it, you’ll often see import errors, which can be frustrating.

2. Platform-Specific Libraries Require Careful Handling
When building cross-platform Python applications, some libraries like keyboard may require elevated permissions on certain systems (like macOS). In such cases, it’s essential to consider alternative libraries or conditionally handle platform-specific logic.

3. Mocking in Pytest Requires Proper Data Structures
Mocking functions like os.get_terminal_size() isn’t as simple as returning tuples or lists. You must mock the actual structure and behavior of the real object (in this case, a namedtuple resembling os.terminal_size).

Final Thoughts
This morning's coding journey was filled with ups and downs, but each challenge taught me something new. From handling pylint and pytest failures to ensuring my game worked across platforms, I strengthened my approach to Python development, continuous integration, and cross-platform compatibility.

I’ll continue expanding this project, adding more features and tests as I go along, but today’s focus on getting the basics right laid a solid foundation for what’s to come.

Let me know if you’ve had any similar struggles with CI pipelines or platform-specific libraries. I’d love to hear how you resolved them!