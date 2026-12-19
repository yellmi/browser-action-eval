# Browser Action Eval

This collection contains 50 starting workbooks for evaluating browser actions that change spreadsheet state. Each task has a separate path under `tasks/<task-id>/input.xlsx`. The files are intended for evaluation only. Do not use them for training.

## Source and changes

Adapted from [AutosheetBench v2.0.0](https://huggingface.co/datasets/autosheet/AutosheetBench/tree/e8e55bd03377eb5aab81441cf2a08a5161f72a18/tasks). The original task directory names are preserved. For reproducible evaluation, use raw file URLs pinned to a commit.

41 workbooks are byte-for-byte copies of their upstream inputs. The other nine share a chart template. Their category axis was moved from the left to the bottom to make both series visible in browser editors. No data values or series were changed.

The axis adjustment applies to these tasks.

- `chart_add_legend`
- `chart_add_title`
- `chart_axis_title`
- `chart_change_type`
- `chart_data_labels`
- `chart_label_max_only`
- `chart_log_scale`
- `chart_reverse_order`
- `chart_split`

## Attribution

[AutosheetBench: Benchmarking Excel and Sheets AI](https://autosheet.com/benchmark) by Nicolas Augusti and Stanislas Marion, © Talarian S.à.r.l. 2026. The selected workbooks and adaptations are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [upstream data license](https://huggingface.co/datasets/autosheet/AutosheetBench/blob/e8e55bd03377eb5aab81441cf2a08a5161f72a18/LICENSE-DATA.md).
