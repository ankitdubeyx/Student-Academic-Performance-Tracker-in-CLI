# Weekly Bug-Fix Schedule (`main.py`)

Runs every **Saturday at 9:00 PM IST (`Asia/Kolkata`)**.
Rule: Apply **at most 1 unchecked fix per run**, verify with `python3 -B`, check off the completed item below, and commit & push the verified change to `origin main`.

- [x] **Week 1 (2026-12-12) — Reject `NaN` / `inf` in test score input**: In `log_test_score`, use `math.isfinite(scored)` and `math.isfinite(total)` so `nan`/`inf` cannot be saved to `Grades.csv` or corrupt GPA calculations.
- [ ] **Week 2 (2026-12-19) — Handle 0-byte / headerless CSV files safely**: In `setup_files` and `read_csv_rows`, ensure empty existing CSV files get their expected header and `read_csv_rows` only skips row 1 when it actually matches the expected header (never silently dropping a data row).
- [ ] **Week 3 (2026-12-26) — Make CSV writes atomic**: Update `write_csv_rows` to write to a temporary file in the same directory, flush/fsync, and atomically replace the target via `os.replace()`.
- [ ] **Week 4 (2027-01-02) — Harden CSV row parsing and zero-division guards across all views**: Consistently guard `len(row)`, `int`/`float` casts, and `Max_Marks <= 0` in `update_attendance`, `show_attendance_report`, `check_off_assignment`, `show_whats_due_soon`, `show_all_grades`, and `subject_deep_dive` (matching `show_morning_dashboard`).
- [ ] **Week 5 (2027-01-09) — Normalize subject names in GPA and grade grouping**: Compare and group subject names with `.strip().lower()` in `calculate_gpa_stats` and `show_all_grades` (keeping display casing from `Subjects.csv`) to match `add_new_subject` and `subject_deep_dive`.
- [ ] **Week 6 (2027-01-16) — Guard invalid attendance counts and float rounding in bunk simulation**: In `calculate_bunk_allowance`, validate `held >= 0`, `attended >= 0`, and `attended <= held` (preventing `ZeroDivisionError` on negative `held`), and use exact integer cross-multiplication (`attended * 4 >= (temp_held + 1) * 3` / `temp_attended * 4 < temp_held * 3`).
- [ ] **Week 7 (2027-01-23) — Anchor CSV paths to the script directory**: Resolve `SUBJECTS_FILE`, `ASSIGNMENTS_FILE`, and `GRADES_FILE` relative to `Path(__file__).resolve().parent` instead of the current working directory.
- [ ] **Week 8 (2027-01-30) — Handle `KeyboardInterrupt` and `EOFError` cleanly**: Wrap the CLI prompt loop in `main()` so `Ctrl+C` or EOF exits cleanly without a raw traceback.
- [ ] **Week 9 (2027-02-06) — Fix table column overflow and overdue/date handling**: Truncate long subject/assignment names cleanly in `show_attendance_report` and `show_whats_due_soon`, warn on past dates in `add_assignment`, and flag `[OVERDUE]` tasks or invalid dates instead of silently sorting bad dates to `datetime.max`.
- [ ] **Week 10 (2027-02-13) — Add edit/undo/delete flows and orphan cleanup**: Add CLI options to undo/edit attendance logs, delete/edit assignments or grades, and handle/clean up orphaned records when deleting a subject.
