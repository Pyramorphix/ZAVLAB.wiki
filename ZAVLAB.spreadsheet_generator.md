# Spreadsheet Generator Documentation

`ZAVLAB.spreadsheet_generator` is a tool designed for generating convenient spreadsheets for collecting and simple processing of laboratory data.

---

# Fields (`Field` Class)

Each `Field` represents one column or one certain number in the experiment (see [Experiments](#experiments-experiment-class)).

## Structure

The `Field` class includes the following parameters:

- `Field.id: int` - Unique ID of the field in the experiment. Generated automatically.
- `Field.label: str` - Header of the field.
> [!NOTE]
> Labels must be unique for each field within one experiment (see [Experiments](#experiments-experiment-class)) for the formulas to work correctly.
- `Field.unit: str` (optional) - Measure unit of field value (e.g., "cm", "kg", "J"). Used only for aesthetic purposes.
- `Field.field_type: str` - Type of the field. Can be either "gathered", "calculated", or "const". See [Field Types](#field-types) for more details.
- `Field.error: int | float | str | None` - Experimental error for "gathered" fields. See [Gathered Field](#gathered) for more details.
- `Field.formula: int | float | str | None` - Formula for computing a value in "calculated" fields. See [Calculated Field](#calculated) for more details.
- `Field.value: int | float | str | None` - Value of "const" fields. See [Const Field](#const) for more details.

## Field Types

### Gathered

This is an empty field for collecting experimental data. For this type, the `Field.error` parameter represents the experimental error. Parameters `Field.formula` and `Field.value` are ignored for this type.

#### Error Formatting

- **Empty error column**: Use `None` (set by default)
- **Constant Errors**: Use an integer or float (e.g., `4`, `0.05`).
- **Value-Dependent Errors**: Use an Excel-style formula with `val` (e.g., `0.04 * val + 0.1`).
- **First Value-Dependent Errors**: Use an Excel-style formula with `first` (e.g., `0.05 * first`).
- **Percentage Errors**: Use a percentage (e.g., `10%`, `0.5%`).
- **Least Significant Digit (LSD)**: Use `lsd` for errors dependent on the least significant digit of the value.

> [!NOTE]
> `lsd` calculations are based on the first value in the column (just like `first`). For example, if the values are `1200, 1256, 1340`, the error will be `100` for all values.

All error types can be combined into an Excel-recognizable formula (e.g., `0.05 / 4 * val + 2% + 4 * lsd`).

#### What if I don't want the error column to appear?

Set `Field.error = 0` to prevent the error column from being generated.

### Calculated

This field type is used for values computed by a given formula. The `Field.formula` parameter is used for this type. Parameters `Field.error` and `Field.value` are ignored.

#### Formula Formatting

Formulas are strings containing Excel-readable formulas using field labels (e.g., `m * v^2 / 2`). Labels are automatically replaced with field coordinates during spreadsheet generation.

### Const

This field type is for quantities that don't change during the experiment. The `Field.value` parameter is used for this type. Const fields also have `Field.error` parameter. It works the same as for "gathered" fields. Parameter `Field.formula` is ignored.

#### Value Formatting

Can be any number or string. If `None`, the cell is generated empty.

#### Error Formatting

Same as for "gathered" fields, except `val` and `first` here mean the same thing - the value of the constant.

---

# Experiments (`Experiment` Class)

An `Experiment` is a collection of fields for a certain experiment.

## Structure

The `Experiment` class includes the following parameters:

- `Experiment.id: int` - Unique ID of the experiment in a spreadsheet. Generated automatically.
- `Experiment.title: str` - The label of the experiment. By default, set to `"Experiment {self.id}"`.
- `Experiment.fields: list[Field]` - List of "gathered" and "calculated" fields in the experiment.
- `Experiment.constants: list[Field]` - List of "const" fields in the experiment.
- `Experiment.amount: int` - Number of rows in the experiment. By default, set to 10.

## Methods

### `Experiment.add_field()`

Adds a field to the `self.fields` list. Supports two types of arguments:

- `field: Field` - A `Field` object.
- `label: str`, `unit: str` (optional), `field_type: str`, `error: str | int | float` (optional), `formula: str | int | float` (optional), `value: str | int | float` (optional). If these are passed, `Field` object is assembled from them.

Passed `Field` is validated, receives an ID, and then added to the list.

---

# Spreadsheets (`Spreadsheet` Class)

A `Spreadsheet` object is a collection of experiments.

## Structure

- `experiments: list[Experiment]` - List of all experiments in the spreadsheet.

## Methods

### `Spreadsheet.add_experiment()`

Adds an experiment to the `self.experiments` list. Supports two types of arguments:

- `experiment: Experiment` - An `Experiment` object.
- `title: str`, `fields: list[Field]` (optional), `constants: list[Field]`, `amount: int` (optional).

Passed `Experiment` is validated, receives an ID, and then added to the list.

### `Spreadsheet.add_field()`

Adds a specified field to the specified experiment in `self.experiments`.

The first argument must be
- `experiment: str | int` - Either experiment label, or its ID

Then, everything is the same as for `Experiment.add_field`. Supports two types of arguments:

- `field: Field` - A `Field` object.
- `label: str`, `unit: str` (optional), `field_type: str`, `error: str | int | float` (optional), `formula: str | int | float` (optional), `value: str | int | float` (optional). If these are passed, `Field` object is assembled from them.

Passed `Field` is validated, receives an ID, and then added to the appropriate list.

---

# Generators (`****Generator` Class)

Here, `****` must be replaced with file extension. Currently supported:
- `.xslx` (`XLSXGenerator` class)

Generators are `Spreadsheet` child classes used to assemble spreadsheet files of a given file type from the `self.experiments` list.

## Structure

- `experiments: list[Experiment]` - List of all experiments in the spreadsheet.

## Methods

### `****Generator.generate()`

Assembles a spreadsheet file from the `self.experiments` list in the given output location.

#### Arguments
- `output_file: str` - File path to desired output file. The format is: `Path/to/file/filename` (without file extension!) XLSXGenerator for this example will generate `Path/to/file/filename.xlsx`

## Other
There is a convenient function to get a generator for desired file extension:
### `get_spreadsheet_generator()`
Returns the appropriate `****Generator` object for given file extension. If no extension is specified, `xlsx` is chosen by default.
#### Arguments
- `filetype: str` - file extension (supported: `xlsx`)

---

# Example Usage
Can also be found in `spreadsheet_generation.py` in `ZAVLAB.examples`

```python
from pathlib import Path
from ZAVLAB.spreadsheet_generator import get_spreadsheet_generator

if __name__ == "__main__":

    # Get spreadsheet generator.
    # We haven't specified file extension, so by default it will be XLSXGenerator
    spreadsheet = get_spreadsheet_generator()


    # Add empty experiment with title "Ohm's law" and 16 rows.
    # It's the first experiment in the spreadsheet, so its id will be set to 1
    spreadsheet.add_experiment(title="Ohm's law", amount=16)


    # Add fields to the experiment. We pass
    # experiment=1 which will be treated as the id

    # Good!
    # Field "V, mV" for voltage measurement.
    # The error is 0.01 mV + 0.03 * value
    spreadsheet.add_field(experiment=1, field_type="gathered",   label="V",     unit="mV",  error="3% + 0.01")
    
    # Good!
    # Field "I, mA" for current measurement.
    # The error is last significant digit of the first value
    spreadsheet.add_field(experiment=1, field_type="gathered",   label="I",     unit="mA",  error="lsd")

    # Good!
    # Field "R, Ohm" for resistance calculating.
    # The formula is V / I
    spreadsheet.add_field(experiment=1, field_type="calculated", label="R_mes", unit="Ohm", formula="V / I")
    
    # Bad!
    # Field "R_act, Ohm" for actual resistance (20 Ohm).
    # Use "const" field instead for this purpose
    spreadsheet.add_field(experiment=1, field_type="calculated", label="R_act", unit="Ohm", formula="20")

    # Okay!
    # Field "Konst?" with text value.
    # Will work fine, but can cause problems if you'll try passing it to a formula like "Konst? / 2"
    spreadsheet.add_field(experiment=1, field_type="const", label="Konst?", value="NO")  # НЕ БРАТЬ КОНСТА!

    # Good!
    # Constant tau = 2 * pi.
    # Can be used for calculations
    spreadsheet.add_field(experiment=1, field_type="const", label="tau", value="6.28")

    # Good!
    # Mass of experimental body.
    # Value is not specified, so the cell will be empty
    spreadsheet.add_field(experiment=1, field_type="const", label="mass", unit="kg")

    # An example showing we can pass constants to formulas
    spreadsheet.add_field(experiment=1, field_type="calculated", label="test", formula="tau * mass")

    # We can also pass text fields to formulas,
    # but this is kinda useless and can cause some errors
    spreadsheet.add_field(experiment=1, field_type="calculated", label="Брать Конста?", formula="Konst?")


    # Add empty experiment with title "Kinetic energy" with 10 rows (default).
    # It's the second experiment in the spreadsheet, so its id will be set to 2
    spreadsheet.add_experiment(title="Kinetic energy")
    

    # Add fields to the experiment. We pass experiment="Kinetic energy"
    # which will be treated as the label.
    # We can just as well pass experiment=2

    # Good!
    # Field "m, kg" for object mass.
    # The error is 4 * least significant digit of the first value
    spreadsheet.add_field(experiment="Kinetic energy", label="m", unit="kg", field_type="gathered", error="4 * lsd")

    # Good!
    # Field "v, m/s" for object speed.
    # The error is 0.05 m/s + 0.02 * value
    spreadsheet.add_field(experiment="Kinetic energy", label="v", unit="m/s", field_type="gathered", error="2% + .05")

    # Okay!
    # Gathered field with no error.
    # We set error=0, so no error column will be generated for this.
    spreadsheet.add_field(experiment="Kinetic energy", label="no_err", field_type="gathered", error=0)

    # Good!
    # Field "K, J" for kinetic energy calculating.
    # The formula is m * v^2 / 2
    spreadsheet.add_field(experiment="Kinetic energy", label="K", unit="J", field_type="calculated", formula="m*v^2/2")

    # Good!
    # Constant field "g, m/s^2" for gravitational acceleration.
    # Has error of 0.01 m/s^2
    spreadsheet.add_field(experiment="Kinetic energy", label="g", unit="m/s^2", field_type="const", value="9.81", error=0.01)


    # Printing the spreadsheet generator
    # (It has nice __str__ representation)
    print(spreadsheet)

    # Setting path to ../output/
    path = Path().parent.absolute() / "output"

    # Generating output/spreadsheet.xlsx
    spreadsheet.generate(f"{path}/spreadsheet")
```
This code will output the following spreadsheet:
![image](https://github.com/user-attachments/assets/4120e1a8-a547-4393-9da5-f18c11ae9069)
