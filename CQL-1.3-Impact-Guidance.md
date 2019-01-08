# CQL 1.3 Impact Guidance

This topic discusses changes between the 1.2 and 1.3 versions of the specification and assessing the potential impact of those changes on existing CQL content. A high-level description of the changes can be found on the [history](http://cql.hl7.org/history.html) page of the specification. There is also a detailed [change log](https://cql.hl7.org/v1.3-changelog.html).

## Ratio and Date Types
CQL 1.3 supports two new system-defined types, [Ratio](https://cql.hl7.org/09-b-cqlreference.html#ratio) and [Date](https://cql.hl7.org/09-b-cqlreference.html#date). Ratios represent a relationship between two quantities, such as a titre (e.g. `1:128`), or a concentration (e.g. `5 'mg':10'mL'`).

## Added `difference of` and `duration between` syntax

CQL 1.3 added support for `difference of` and `duration between` syntax. In CQL 1.2, `duration` as a keyword could only be applied to intervals, where difference could only be used with a between:

    difference in days between DateTimeX and DateTimeY
    duration in days of IntervalX

In CQL, the grammar was updated to allow difference and duration to be applied to intervals, as well as to date and time values using the `between` keyword:

    difference in days of IntervalX
    duration in days between DateTimeX and DateTimeY

## Relaxed quantity semantics
In CQL 1.2, invalid quantity arithmetic and comparison operations were defined to return an error at runtime (i.e. when the expression is evaluated):

    3 'cm' + 12 's'

In 1.2, this expression would have resulted in a run-time error, but in 1.3, the semantics were relaxed to return `null` instead.

## Exists now ignores null elements
In 1.2, `exists` was defined to return `true` for any non-empty list, even if the list only had `null` elements:

    exists { null }

In 1.2, this expression would return `true`, but in 1.3, the exists operator was changed to ignore `null` elements, consistent with other aggregate operators such as `Min`, `Max`, and `Count`. The result is that if a list only contains `null` elements, `exists` will now return false.

## Implicit conversion from Integer or Decimal to Quantity
CQL 1.3 now supports implicit conversion from an Integer or Decimal to a Quantity:

    2 + 5 'mg'

In 1.2, this expression would result in an error, but in 1.3, the Integer value (`2`) is implicitly converted to a quantity with a default unit of `'1'`.

## Equality semantics
In CQL 1.3, equality for types with components now returns `null` only if the values have different elements specified:

    @2014 = @2014
    @2014-01 = @2014

In 1.2, both these expressions would return `null`, on the grounds that since the values have unknown components, complete equality cannot be known. In 1.3, the first expression will return `true`, but the second expression will return `null`, because the values have difference components specified. Note that the previous behavior can still be achieved if necessary by performing the comparison at the `millisecond` precision:

    @2014 same millisecond as @2014

This behavior is true for structured values as well:

    { id: 1, name: 'Joe', phone: null } = { id: 1, name: 'Joe', phone: null }
    { id: 2, name: 'John', phone: '123-4567' } = { id: 2, name: 'John', phone: null }

In 1.2, both these expressions would return `null`, again, on the grounds that since the values have unknown components, complete equality cannot be known. But in 1.3, the first expression will return `true`, but the second expression will return `null`, because the values have different components specified.

## List membership and duplicate detection

## Date and time equality and comparison semantics


