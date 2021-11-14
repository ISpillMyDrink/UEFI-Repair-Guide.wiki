A few notes on some of the most important signals on any given platform, what generates them under which conditions, and how firmware is related with their (de-)assertion.


### Intel Platforms

#### PWROK
+ Input to the PCH
+ Assertion indicates stable PCH core power rails
+ Upon deassertion the PCH will assert PLTRST#

#### RSMRST#
+ Input to the PCH
+ Assertion resets configuration registers in the suspend well
+ Deassertion indicates stable suspend plane
+ Many PCH hardstraps are sampled at deassertion

#### PLTRST#
_TODO_

#### PWRBTN#
_TODO_

#### SLP_S3#
_TODO_

#### SLP_S4#
_TODO_

#### SLP_S5#
_TODO_
