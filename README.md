# malabar-delay-audit
  shipment_id   ship_date origin_hub via_hub dest_hub vehicle_type  weight_kg  \
0     SH00001  2026-07-24        H07     H01      H09          LCV       1934   
1     SH00002  2026-08-26        H01     H06      H03          MCV       1355   
2     SH00003  2026-07-16        H05     H06      H03          HCV       1387   
3     SH00004  2026-07-16        H10     H08      H06          HCV       1183   
4     SH00005  2026-08-28        H03     H05      H02          HCV       3915   

   promised_hours  actual_hours  delayed via_arrival_time     cause_code  
0              48          46.1        0            14:19        weather  
1              48          44.1        0            16:28        weather  
2              72          68.2        0            06:38  documentation  
3              72          69.5        0            22:48        traffic  
4              36          32.5        0            09:10        weather   
 shipment_id          object
ship_date            object
origin_hub           object
via_hub              object
dest_hub             object
vehicle_type         object
weight_kg             int64
promised_hours        int64
actual_hours        float64
delayed               int64
via_arrival_time     object
cause_code           object
dtype: object 
   hub_id       city  docks  staff_per_shift shift_change_time
0    H01  Mangaluru      5               14             06:00
1    H02  Bengaluru     11               18             06:00
2    H03     Mysuru     10               10             06:00
3    H04   Hubballi      8               21             14:30
4    H05   Belagavi      8               21             06:00
5    H06      Kochi      7                9             06:00
6    H07        Goa      8               16             14:30


Missing values:
 shipment_id         0
ship_date           0
origin_hub          0
via_hub             0
dest_hub            0
vehicle_type        0
weight_kg           0
promised_hours      0
actual_hours        0
delayed             0
via_arrival_time    0
cause_code          0
dtype: int64

Overall delay rate: 0.148

Cause codes among DELAYED trips:
cause_code
weather              0.561
traffic              0.106
vehicle_breakdown    0.092
unknown              0.091
documentation        0.076
dock_wait            0.074
Name: proportion, dtype: float64

Cause codes among ON-TIME trips (should be empty/none):
cause_code
weather              2445
vehicle_breakdown     463
unknown               398
dock_wait             383
documentation         378
traffic               378
Name: count, dtype: int64

Share of delays coded weather, by via_hub (flat = suspicious):
via_hub
H01    0.56
H02    0.54
H03    0.58
H04    0.54
H05    0.61
H06    0.51
H07    0.60
H08    0.59
H09    0.58
H10    0.50
Name: is_weather, dtype: float64

Share coded weather, by month:
m
6    0.54
7    0.55
8    0.59
Name: is_weather, dtype: float64


Delay rate by arrival hour at transit hub:
           mean  count
arr_hour              
6         0.130    262
7         0.122    262
8         0.136    272
9         0.144    243
10        0.129    263
11        0.127    260
12        0.171    257
13        0.164    286
14        0.198    506
15        0.187    546
16        0.111    261
17        0.137    263
18        0.112    240
19        0.170    277
20        0.160    256
21        0.151    258
22        0.090    267
23        0.130    238

Delay rate: within 60 min of shift change vs not:
                    mean  count
near_shift_change              
False              0.141   4806
True               0.234    411

Delay rate by via_hub:
          mean  count
via_hub              
H01      0.146    512
H02      0.134    552
H03      0.125    551
H04      0.185    535
H05      0.130    537
H06      0.152    493
H07      0.161    545
H08      0.135    511
H09      0.165    480
H10      0.148    501

Delay rate by vehicle type:
               mean  count
vehicle_type              
HCV           0.146   1743
LCV           0.137   1718
MCV           0.161   1756

Delay rate by weight band:
weight_band
(80.999, 1132.0]    0.137
(1132.0, 2158.0]    0.141
(2158.0, 3171.0]    0.158
(3171.0, 4200.0]    0.156
Name: delayed, dtype: float64

Delay rate by docks per staff:
staff_per_dock
(0.999, 1.636]    0.139
(1.636, 2.625]    0.160
(2.625, 3.25]     0.141
Name: delayed, dtype: float64
/tmp/ipykernel_566/50334829.py:5: UserWarning: Could not infer format, so each element will be parsed individually, falling back to `dateutil`. To ensure parsing is consistent and as-expected, please specify a format.
  t = pd.to_datetime(x, errors="coerce")
/tmp/ipykernel_566/50334829.py:5: UserWarning: Could not infer format, so each element will be parsed individually, falling back to `dateutil`. To ensure parsing is consistent and as-expected, please specify a format.
  t = pd.to_datetime(x, errors="coerce")

  
One-page rule (decision tree, depth 3):
|--- mins_from_shift_change <= 89.50
|   |--- arr_hour <= 13.50
|   |   |--- mins_from_shift_change <= 59.50
|   |   |   |--- class: False
|   |   |--- mins_from_shift_change >  59.50
|   |   |   |--- class: False
|   |--- arr_hour >  13.50
|   |   |--- via_staff_per_shift <= 20.00
|   |   |   |--- class: False
|   |   |--- via_staff_per_shift >  20.00
|   |   |   |--- class: False
|--- mins_from_shift_change >  89.50
|   |--- weight_kg <= 1765.50
|   |   |--- via_staff_per_shift <= 15.00
|   |   |   |--- class: False
|   |   |--- via_staff_per_shift >  15.00
|   |   |   |--- class: False
|   |--- weight_kg >  1765.50
|   |   |--- weight_kg <= 1938.50
|   |   |   |--- class: False
|   |   |--- weight_kg >  1938.50
|   |   |   |--- class: False

Tree accuracy: 0.852 | baseline (always on-time): 0.852
7    H08       Pune      4               13             06:00
8    H09  Hyderabad      7               12             06:00
9    H10    Chennai     12               19             22:00
