# Countdown image updater for SPM poster

This script reads configuration from countdown_config.json and writes a new poster image with the current "days left" number overlaid.

Requirements
- Python 3.8+
- Pillow (PIL)

Usage
1. Place your base poster image (without the dynamic number) in the repository and set its filename in countdown_config.json (base_image).
2. Add a TTF font to the repo and set font_path in the config, or leave blank to use PIL default font.
3. Tweak pos_x_percent, pos_y_percent, and font_size_percent in countdown_config.json so the number appears exactly where you want it.
4. Run: python scripts/update_countdown.py

Behavior
- Reads target_date from config (YYYY-MM-DD) and computes days left from today's date (local timezone) to that target. If days are negative, 0 is used.
- Produces out_image (default: poster_with_countdown.png).
- Exits with code 0 and prints the filename and days left.


