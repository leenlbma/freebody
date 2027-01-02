# Bulk CSV import

[中文](csv-import.md) | [English](csv-import.en.md)

Go to 我的 › 批量导入 CSV (Me › Bulk CSV import). FreeBody checks the **column headers** against the table below, picks the first type with all its required columns and asks you to confirm the import. You can also download a blank template for each type from the same screen. The templates use UTF-8 with a BOM so you can open them directly in Excel.

| Type | Required columns | Optional columns | Existing records on the same date |
|---|---|---|---|
| Strength training | date, exercise, sets, reps | weight, rpe, note | Append |
| Meals | date, food | meal, kcal, p, c, f (if kcal is blank, FreeBody calculates it as 4p + 4c + 9f) | Append |
| Lab results | date, name, value | unit, lo, hi, note | Append |
| Sleep | date, bed, wake | q, note (FreeBody calculates the duration) | Replace |
| Swimming | date, stroke, dist | time (mm:ss), swolf, note | Append |
| Stair climbing | date, min | floors, hr | Append |
| Body measurements | date and at least one of weight, bf, waist, rhr | | Replace |

## Chinese headers

You can also use these Chinese column names directly.

日期、餐次、食物、热量、蛋白质/蛋白、碳水、脂肪、动作、组数、次数、重量、备注、体重、体脂、腰围、静息心率、入睡、起床、质量、指标、数值、单位、下限、上限、时长、层数、心率、泳姿、距离、用时。

## Formatting

- Use `YYYY-MM-DD` for dates (`YYYY/M/D` and `YYYY.M.D` also work) and `HH:MM` for times.
- Enclose fields that contain commas in double quotes, for example `"Row, seated"`.
- FreeBody skips rows with an invalid date or a missing or invalid required number and reports how many it skipped.

## Example

```csv
date,exercise,sets,reps,weight,RPE
2026-10-01,Barbell bench press,3,8,50,7
2026-10-01,Lat pulldown,3,10,45,
```

> CSV files may contain personal health data. Please keep them out of the repository.
