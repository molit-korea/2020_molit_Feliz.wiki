철도 이용은 매우 편리한 교통임에 틀림없지만 전국적 이동이 가능하기 때문에 코로나 전파의 도화선 역할을 할 수 있다. 특히 2차 대유행으로 그 긴장이 최고조에 다다른 현재, 국민들의 철도 이용에 소극적일 수 밖에 없다. 이에 코로나 시대에서 일별 철도 이용객 수와 코로나 확진자 수를 비교한 데이터를 제공함으로써 국민 스스로 많이 이용하지 않는 날을 예측해 조심히 철도를 이용하게 하고 안전한 이동을 도모한다. 또한 코레일의 열차 내 창가 좌석 우선 배정 방식 도입을 한 후 철도 이용객 수의 변화와 창가 좌석 우선배정 방식의 상관관계를 알아본다.

2~3월 1차 대유행과 산발적으로 나타는 나머지 시기의 데이터에 근거 하여 현 2차 대유행 시기에 더욱 조심해 철도를 이용할 수 있는데에 도움이 되고자 한다.

## 1.2019년과 2020년의 간선철도 이용객 수 비교

(간선철도:경부선, 호남선, 전라선, 중앙선, 장항선)

<pre>
<code>
from google.colab import auth
auth.authenticate_user()

from google.colab import drive
drive.mount('/content/gdrive')

path = '/content/gdrive/My Drive/DACON/'
</code>
</pre>

Drive already mounted at /content/gdrive; to attempt to forcibly remount, call drive.mount("/content/gdrive", force_remount=True).

<pre>
<code>
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

plt.rcParams["figure.figsize"] = (15,10)
plt.rcParams['lines.linewidth'] = 2
plt.rcParams['lines.color'] = 'b'
plt.rcParams['axes.grid'] = True

</code>
</pre>

<pre>
<code>
import matplotlib
%config InlineBackend.figure_format = 'retina'
 
!apt -qq -y install fonts-nanum
 
import matplotlib.font_manager as fm
fontpath = '/usr/share/fonts/truetype/nanum/NanumBarunGothic.ttf'
font = fm.FontProperties(fname=fontpath, size=9)
plt.rc('font', family='NanumBarunGothic') 
matplotlib.font_manager._rebuild()

</code>
</pre>


fonts-nanum is already the newest version (20170925-1).
The following package was automatically installed and is no longer required:
  libnvidia-common-440
Use 'apt autoremove' to remove it.
0 upgraded, 0 newly installed, 0 to remove and 39 not upgraded.


역의 주소를 확인하기 위한 코드

크롤링으로 역 주소, 노선 검색


<pre>
<code>
fonts-nanum is already the newest version (20170925-1).
The following package was automatically installed and is no longer required:
  libnvidia-common-440
Use 'apt autoremove' to remove it.
0 upgraded, 0 newly installed, 0 to remove and 39 not upgraded.


역의 주소를 확인하기 위한 코드

크롤링으로 역 주소, 노선 검색
</code>
</pre>

<pre>
<code>

# tr_addr 역 주소, 노선
tr_addr = pd.read_csv(path+'TR_final.csv',encoding='CP949')

# 2019, 2020 일 별,역 별 간선철도 이용객 수 
tr_2019 = pd.read_csv(path+'KR_TB_TR_STN_DAY_CON_20190101_20190531_UTF8.csv',encoding='CP949')
tr_2020 = pd.read_csv(path+'KR_TB_TR_STN_DAY_CON_20200101_20200531_UTF8.csv',encoding='CP949')

</code>
</pre>

<pre>
<code>
tr_addr.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105453802-293ad900-5cc4-11eb-89d5-21fc0ad60ad0.png)

<pre>
<code>
tr_2019.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105453836-3a83e580-5cc4-11eb-95e9-407db4e97736.png)

<pre>
<code>
tr_2020.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105453866-4c658880-5cc4-11eb-98d9-a400d47d0422.png)

tr_2020에 없는 tr_2019역 삭제

<pre>
<code>
tr_2019 = tr_2019[tr_2019['STN_CD_NM'].isin(list(SET_STN_20))]
</code>
</pre>

<pre>
<code>
SET_STN_19 = set( tr_2019['STN_CD_NM'].tolist() ) #2019 data내에 있는 station
SET_STN_20 = set( tr_2020['STN_CD_NM'].tolist() ) #2020 data내에 있는 station

tr_2019 = tr_2019[tr_2019['STN_CD_NM'].isin(list(SET_STN_20))]
</code>
</pre>


tr_addr을 이용
tr_2019, tr_2020에 지역명 추가

<pre>
<code>
province_list = list( set( tr_addr['province'].tolist() ) )

province_dict = dict()
for province in province_list:
    province_dict[province] = set()


province_dict
</code>
</pre>

{'강원도': set(),
 '경기도': set(),
 '경상남도': set(),
 '경상북도': set(),
 '광주광역시': set(),
 '대구광역시': set(),
 '대전광역시': set(),
 '부산광역시': set(),
 '서울특별시': set(),
 '세종특별자치시': set(),
 '울산광역시': set(),
 '인천광역시': set(),
 '전라남도': set(),
 '전라북도': set(),
 '충청남도': set(),
 '충청북도': set()}

<pre>
<code>
for stn in tr_addr.values.tolist():
    province_dict[stn[1]].add(stn[0])
</code>
</pre>

<pre>
<code>
STN_CD_NM_2019 = tr_2019['STN_CD_NM'].tolist()
STN_CD_NM_2020 = tr_2020['STN_CD_NM'].tolist()

STN_2019 = list()
STN_2020 = list()

for stn in STN_CD_NM_2019:
    for prov in province_dict:
        if stn in province_dict[prov]:
            STN_2019.append(prov)

for stn in STN_CD_NM_2020:
    for prov in province_dict:
        if stn in province_dict[prov]:
            STN_2020.append(prov)
</code>
</pre>

<pre>
<code>
tr_2019['province'] = STN_2019
tr_2020['province'] = STN_2020
</code>
</pre>

승차인원('ABRD_PRNB'), 하차인원('GOFF_PRNB') 의 type을 string에서 int로 변경

<pre>
<code>

tr_2019['2019_ABRD_PRNB'] = tr_2019[' ABRD_PRNB '].map(lambda x: int(x[1:-1].replace('-','0').replace(',','')) )
tr_2019['2019_GOFF_PRNB'] = tr_2019[' GOFF_PRNB '].map(lambda x: int(x[1:-1].replace('-','0').replace(',','')) )
tr_2019['2019_total'] = tr_2019['2019_ABRD_PRNB'] + tr_2019['2019_GOFF_PRNB']

tr_2020['2020_ABRD_PRNB'] = tr_2020[' ABRD_PRNB '].map(lambda x: int(x[1:-1].replace('-','0').replace(',','')) )
tr_2020['2020_GOFF_PRNB'] = tr_2020[' GOFF_PRNB '].map(lambda x: int(x[1:-1].replace('-','0').replace(',','')) )
tr_2020['2020_total'] = tr_2020['2020_ABRD_PRNB'] + tr_2020['2020_GOFF_PRNB']
</code>
</pre>

<pre>
<code>
#### 불필요한 column data 제거
tr_2019 = tr_2019.drop(['STN_CD',' ABRD_PRNB ',' GOFF_PRNB '], axis=1)
tr_2020 = tr_2020.drop(['STN_CD',' ABRD_PRNB ',' GOFF_PRNB '], axis=1)
tr_addr = tr_addr.drop(['district', 'route'], axis=1)
</code>
</pre>

전국 간선철도 이용객 수 합
2019년, 2020년

<pre>
<code>
korea_tr_2019 = tr_2019.groupby(['RUN_DT'], as_index=False).sum().astype(float)
korea_tr_2020 = tr_2020.groupby(['RUN_DT'], as_index=False).sum().astype(float)


# 2019년 0229(np.nan) 추가
col_2019 = korea_tr_2019.columns
leapday = korea_tr_2019.index[korea_tr_2019['RUN_DT'] == 20190228].tolist()
korea_tr_2019 = pd.DataFrame( np.insert(korea_tr_2019.values, leapday, values=[20190229., np.nan, np.nan, np.nan], axis=0) )
korea_tr_2019.columns = col_2019
</code>
</pre>

<pre>
<code>
korea_tr_2019.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454076-a9f9d500-5cc4-11eb-897b-6ae79a21b355.png)

<pre>
<code>
# day(x axis)
day = korea_tr_2020['RUN_DT'].map(lambda x: str(x)[4:-2] )

# index of 1st day of month
day_xticks =  list( x for x in range(day.shape[0]) if day[x][2:] == '01' ) 
day_xlabel =  list( day[x] for x in day_xticks)
</code>
</pre>

<pre>
<code>
plt.plot(day, korea_tr_2020['2020_total'], label='2020')
plt.plot(day, korea_tr_2019['2019_total'], label='2019')

plt.legend(loc='best')
plt.title('연도별 간선철도 이용객 수 비교')
plt.xticks(day_xticks, label=day_xlabel)
plt.ylabel('이용객 수 [백 만]')
plt.xlabel('날짜')

plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454156-c1d15900-5cc4-11eb-973e-5475123f6302.png)

코로나 본격적인 유행인 2월에 19년에 비해 철도 이용객 수가 급격히 줄은 것을 확인하였고
3월 이후 증가 추세가 보인다.


지역별 간선철도 이용객 수

<pre>
<code>
tr_province_list = [pd.DataFrame(), '서울특별시',
                    pd.DataFrame(), '부산광역시',
                    pd.DataFrame(), '대구광역시',
                    pd.DataFrame(), '광주광역시',
                    pd.DataFrame(), '인천광역시',
                    pd.DataFrame(), '대전광역시',
                    pd.DataFrame(), '울산광역시',
                    pd.DataFrame(), '세종특별자치시',
                    pd.DataFrame(), '경기도',
                    pd.DataFrame(), '강원도',
                    pd.DataFrame(), '충청북도',
                    pd.DataFrame(), '충청남도',
                    pd.DataFrame(), '전라북도',
                    pd.DataFrame(), '전라남도',
                    pd.DataFrame(), '경상북도',
                    pd.DataFrame(), '경상남도']
                    
title = ['서울특별시','부산광역시','대구광역시','광주광역시',
          '인천광역시','대전광역시','울산광역시','세종특별자치시',
          '경기도','강원도','충청북도','충청남도',
          '전라북도','전라남도','경상북도','경상남도']

# 지역별로
for idx in range( len(tr_province_list)//2 ):
    prv_nm = tr_province_list[2*idx+1]

    pssngr_2019 = tr_2019[ tr_2019['province']==prv_nm ].groupby(['RUN_DT'], as_index=False).sum()
    pssngr_2020 = tr_2020[ tr_2020['province']==prv_nm ].groupby(['RUN_DT'], as_index=False).sum()    
    
    pssngr_2019 = pssngr_2019.astype(float)
    pssngr_2020 = pssngr_2020.astype(float)

    # 2019 02 29 추가 (float type: not a number)
    leapday = pssngr_2019.index[pssngr_2019['RUN_DT'] == 20190228].tolist()
    pd.DataFrame(np.insert(pssngr_2019.values, leapday, values=[20190229., np.nan, np.nan, np.nan], axis=0))
   
    # 2019, 2020
    tr_province_list[2*idx+0] = pd.concat( [pssngr_2019, pssngr_2020[pssngr_2020.columns[:]]], axis=1 )


</code>
</pre>

<pre>
<code>
tr_Seoul      = tr_province_list[0]
tr_Busan      = tr_province_list[2]
tr_Daegu      = tr_province_list[4]
tr_Gwangju    = tr_province_list[6]
tr_Incheon    = tr_province_list[8]
tr_Daejeon    = tr_province_list[10]
tr_Ulsan      = tr_province_list[12]
tr_Sejong     = tr_province_list[14]
tr_Gyeonggi   = tr_province_list[16]
tr_Gangwon    = tr_province_list[18]
tr_Chungbuk   = tr_province_list[20]
tr_Chungnam   = tr_province_list[22]
tr_Jeonbuk    = tr_province_list[24]
tr_Jeonnam    = tr_province_list[26]
tr_Gyeongbuk  = tr_province_list[28]
tr_Gyeongnam  = tr_province_list[30]

Seoul     = tr_Seoul['2019_total'],     tr_Seoul['2020_total']
Busan     = tr_Busan['2019_total'],     tr_Busan['2020_total']
Daegu     = tr_Daegu['2019_total'],     tr_Daegu['2020_total'] 
Gwangju   = tr_Gwangju['2019_total'],   tr_Gwangju['2020_total']
Incheon   = tr_Incheon['2019_total'],   tr_Incheon['2020_total']
Daejeon   = tr_Daejeon['2019_total'],   tr_Daejeon['2020_total']
Ulsan     = tr_Ulsan['2019_total'],     tr_Ulsan['2020_total']
Sejong    = tr_Sejong['2019_total'],    tr_Sejong['2020_total']
Gyeonggi  = tr_Gyeonggi['2019_total'],  tr_Gyeonggi['2020_total']
Gangwon   = tr_Gangwon['2019_total'],   tr_Gangwon['2020_total']
Chungbuk  = tr_Chungbuk['2019_total'],  tr_Chungbuk['2020_total']
Chungnam  = tr_Chungnam['2019_total'],  tr_Chungnam['2020_total']
Jeonbuk   = tr_Jeonbuk['2019_total'],   tr_Jeonbuk['2020_total']
Jeonnam   = tr_Jeonnam['2019_total'],   tr_Jeonnam['2020_total']
Gyeongbuk = tr_Gyeongbuk['2019_total'], tr_Gyeongbuk['2020_total']
Gyeongnam = tr_Gyeongnam['2019_total'], tr_Gyeongnam['2020_total']


province_plot = [Seoul, Busan, Daegu, Gwangju,
                 Incheon, Daejeon, Ulsan, Sejong, 
                 Gyeonggi, Gangwon, Chungbuk, Chungnam, 
                 Jeonbuk, Jeonnam, Gyeongbuk, Gyeongnam]
                 
title = ['서울특별시','부산광역시','대구광역시','광주광역시',
          '인천광역시','대전광역시','울산광역시','세종특별자치시',
          '경기도','강원도','충청북도','충청남도',
          '전라북도','전라남도','경상북도','경상남도']

</code>
</pre>

<pre>
<code>
%matplotlib inline
 
fig = plt.figure( figsize = (20,40) )
row, col = 8,2

for i,prv in enumerate(province_plot):
    label = ['2019', '2020']
    ax = fig.add_subplot(row, col, i+1)

    ax.plot(day, prv[1], label=label[1])
    ax.plot(day, prv[0], label=label[0])
    ax.legend(loc='lower left')

    ax.set_title(title[i])
    ax.set_xlabel('day')
    ax.set_ylabel('total passengers')
    ax.set_xticks(day_xlabel)


plt.tight_layout(pad=5)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454341-0d840280-5cc5-11eb-9dc5-1bdd2a504e53.png)
![](https://user-images.githubusercontent.com/38639197/105454402-22f92c80-5cc5-11eb-8069-15a46e9e24fd.png)

각 지역별 철도 이용객 수의 편차가 크지 않았다.


## 2. 신규 코로나 확진자 수와 2020년 간선철도 이용객 비교\

(1월 ~ 5월)

<pre>
<code>
path_covid ='/content/gdrive/My Drive/DACON/COVID_19/' 

TimeProvince = pd.read_csv(path_covid+"TimeProvince.csv")
# 발표시간, 누적 퇴원 수, 누적 사망자 수 데이터 삭제
TimeProvince = TimeProvince.drop(['time', 'released', 'deceased'], axis=1)
TimeProvince.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454462-3e643780-5cc5-11eb-96b5-228a0b7e7678.png)

<pre>
<code>
#전국누적확진자
korea_covid = TimeProvince.groupby(['date'], as_index=False).sum()
korea_covid
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454495-4f14ad80-5cc5-11eb-91f6-b004555d783c.png)

<pre>
<code>
# 신규확진자 column 추가

korea_covid['newconfirmed'] = None
korea_covid['newconfirmed'][0] = korea_covid['confirmed'][0]
for i in range(1,len(korea_covid)-1):
    korea_covid['newconfirmed'][i] = korea_covid['confirmed'][i]-korea_covid['confirmed'][i-1]
</code>
</pre>

<pre>
<code>
/usr/local/lib/python3.6/dist-packages/ipykernel_launcher.py:4: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  after removing the cwd from sys.path.
/usr/local/lib/python3.6/dist-packages/ipykernel_launcher.py:6: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  
</code>
</pre>

<pre>
<code>
korea_covid.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454551-6b184f00-5cc5-11eb-97f1-a1d5bcb111b1.png)

<pre>
<code>
# 간선철도 이용자 수 데이터와 size를 맞춰주기 위해 0101 ~ 0119 추가
zero_padding = np.zeros((19,3), dtype=int)

tmp_covid = np.concatenate( (zero_padding, korea_covid.values), axis=0 )
tmp_covid = np.concatenate( (np.asarray(day).reshape(152,1),tmp_covid[:152,1:] ), axis=1)

col = ['day', 'confirmed', 'new_confirmed']
korea_covid = pd.DataFrame( tmp_covid  )
korea_covid.columns = col

korea_covid.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454618-85522d00-5cc5-11eb-87aa-18b4a186250c.png)

<pre>
<code>
plt.plot(day, korea_covid['new_confirmed'])
plt.title('신규 확진자')
plt.legend(loc='best')
plt.ylabel('신규 확진자 수 [명]')
plt.xlabel('날짜')
plt.xticks(day_xticks, label=day_xlabel)

plt.show()
</code>
</pre>

<pre>
<code>
No handles with labels found to put in legend.
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454689-a024a180-5cc5-11eb-9a05-2aa606981310.png)

<pre>
<code>

fig, tr = plt.subplots()
covid = tr.twinx()


tr.plot(day, korea_tr_2020['2020_total'], '#FF5599', label='2020')
tr.set_ylabel('passengers')
tr.grid(False)

covid.plot(day, korea_covid['new_confirmed'], '#445555', label='new_confirmed')
covid.set_ylabel('new_confirmed')
covid.grid(False)

#tr.legend(loc='lower left')
#covid.legend(loc='best')
fig.legend(loc='upper right')

plt.xticks(day_xticks, label=day_xlabel)
plt.show()


</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454734-b6caf880-5cc5-11eb-99bf-a9036aa10cc5.png)

<pre>
<code>
TimeProvince
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454772-c9ddc880-5cc5-11eb-9707-40197ed22779.png)

<pre>
<code>
covid_Seoul     = TimeProvince.loc[TimeProvince['province'] == '서울',:]
covid_Busan     = TimeProvince.loc[TimeProvince['province'] == '부산',:]
covid_Daegu     = TimeProvince.loc[TimeProvince['province'] == '대구',:]
covid_Gwangju   = TimeProvince.loc[TimeProvince['province'] == '광주',:]
covid_Incheon   = TimeProvince.loc[TimeProvince['province'] == '인천',:]
covid_Daejeon   = TimeProvince.loc[TimeProvince['province'] == '대전',:]
covid_Ulsan     = TimeProvince.loc[TimeProvince['province'] == '울산',:]
covid_Sejong    = TimeProvince.loc[TimeProvince['province'] == '세종',:]
covid_Gyeonggi  = TimeProvince.loc[TimeProvince['province'] == '경기도',:]
covid_Gangwon   = TimeProvince.loc[TimeProvince['province'] == '강원도',:]
covid_Chungbuk  = TimeProvince.loc[TimeProvince['province'] == '충청북도',:]
covid_Chungnam  = TimeProvince.loc[TimeProvince['province'] == '충청남도',:]
covid_Jeonbuk   = TimeProvince.loc[TimeProvince['province'] == '전라북도',:]
covid_Jeonnam   = TimeProvince.loc[TimeProvince['province'] == '전라남도',:]
covid_Gyeongbuk = TimeProvince.loc[TimeProvince['province'] == '경상북도',:]
covid_Gyeongnam = TimeProvince.loc[TimeProvince['province'] == '경상남도',:]


covid_list = [covid_Seoul, covid_Busan, covid_Daegu, covid_Gwangju,
              covid_Incheon, covid_Daejeon, covid_Ulsan, covid_Sejong,
              covid_Gyeonggi, covid_Gangwon, covid_Chungbuk, covid_Chungnam,
              covid_Jeonbuk,covid_Jeonnam,covid_Gyeongbuk,covid_Gyeongnam]
</code>
</pre>

<pre>
<code>
covid_Seoul
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105454821-e0841f80-5cc5-11eb-9b2f-b070cd5e11ab.png)



<pre>
<code>

def new_confirmed( covid_data ):
    con = list(covid_data['confirmed'])
    new = [ con[0] ]
    for i in range(1,len(covid_data)-1):
        new.append(con[i]-con[i-1])
    new.append(0)
    new = np.asarray(new)
    covid_data['new_confirmed'] = new
    return covid_data


prov_list = list()
for idx in range(len(covid_list)):
    prov = covid_list[idx]
    prov = new_confirmed(prov)
    # 간선철도 이용자 수 데이터와 size를 맞춰주기 위해 0101 ~ 0119 추가
    zero_padding = np.zeros((19,4), dtype=int)

    tmp_covid = np.concatenate( (zero_padding, prov.values), axis=0 )
    tmp_covid = np.concatenate( (np.asarray(day).reshape(152,1),tmp_covid[:152,1:] ), axis=1)

    col = ['day', 'province', 'confirmed', 'new_confirmed']

    prov = pd.DataFrame( tmp_covid  )
    prov.columns = col
    prov_list.append(prov)




</code>
</pre>

<pre>
<code>
/usr/local/lib/python3.6/dist-packages/ipykernel_launcher.py:9: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  if __name__ == '__main__':
</code>
</pre>

<pre>
<code>
prov_list[0]
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105454984-2640e800-5cc6-11eb-97c8-1b8705b5d59f.png)

<pre>
<code>

fig = plt.figure( figsize = (20,40) )
row, col = 8,2

for i,prv in enumerate(province_plot):
    ax = fig.add_subplot(row, col, i+1)
    ax.plot(day, prv[1], 'r', label='2020') #2020

    covid = ax.twinx()
    covid.plot(day, prov_list[i]['new_confirmed'],'g', label='new_confirmed')
    covid.set_ylabel('new confirmed')

    ax.grid(False)
    ax.set_title(title[i])
    ax.set_xlabel('day')
    ax.set_ylabel('total passengers')
    ax.set_xticks(day_xticks)
    ax.legend(loc='upper left')
    covid.legend(loc='upper right')
    
plt.tight_layout(pad=5)


</code>
</pre>

<pre>
<code>
/usr/local/lib/python3.6/dist-packages/matplotlib/backends/backend_agg.py:214: RuntimeWarning: Glyph 8722 missing from current font.
  font.set_text(s, 0.0, flags=flags)
/usr/local/lib/python3.6/dist-packages/matplotlib/backends/backend_agg.py:183: RuntimeWarning: Glyph 8722 missing from current font.
  font.set_text(s, 0, flags=flags)
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105455094-4c668800-5cc6-11eb-8857-b1e25929af8a.png)
![](https://user-images.githubusercontent.com/38639197/105455182-71f39180-5cc6-11eb-9032-d6ac05cf6a6a.png)

20년 대구철도이용객수 대구코로나확진자수 1~5월 데이터에서 대구,경북을 제외한 지역에서는 확진자가 적기 때문에 표본 수가 적기 때문에
대구,경북 철도 이용객수와 대구 코로나확진자수를 코로나 대유행의 표본으로 삼는다.

<pre>
<code>
fig = plt.figure( figsize = (20,6) )
row, col = 1,2

idx=0
for i,prv in enumerate(province_plot):
    if i==2 or i ==14:
        ax = fig.add_subplot(row, col, idx+1)
        idx+=1
        ax.plot(day, prv[1], 'r', label='2020') #2020

        covid = ax.twinx()
        covid.plot(day, prov_list[i]['new_confirmed'],'g', label='new_confirmed')
        covid.set_ylabel('new confirmed')

        ax.grid(False)
        ax.set_title(title[i])
        ax.set_xlabel('day')
        ax.set_ylabel('total passengers')
        ax.set_xticks(day_xticks)
        ax.legend(loc='upper left')
        covid.legend(loc='upper right')
        
plt.tight_layout(pad=5)


</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105455259-90f22380-5cc6-11eb-8ed4-9ba2c038a4e8.png)

대구 경북의 그래프를 이용해 2차 대유행 시기에서 국민 스스로
철도가 많이 이용되지 않는 날을 예측하여 안전한 이동을 위한 데이터로서 활용될 수 있다.


[코레일의 창가좌석 우선배정방식 도입](https://www.yna.co.kr/view/AKR20200302039400063)

코로나 1차 대유행 시기인 2월 이후, 3월 3일부터 시행된 창가 좌석 우선 배정 방식도입의 효과로 국민들의 불안감이 다소 감소하여 철도 이용객 수가 점차 증가하였고 5월 이태원감염에 의해 코로나 확진자 수가 증가하였지만 철도 이용객수는 줄지 않아 창가 좌석 우선 배정 방식의 효과가 입증되었다.


***
'본 저작물의 저작권은 Apache License v2.0을 따릅니다'