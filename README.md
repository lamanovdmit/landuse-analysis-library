# Landuse Library

Библиотека для анализа структуры землепользования на основе геопространственных данных

## Установка

pip install -r requirements.txt

## Использование

import geopandas as gpd
from landuse_lib import calculate_landuse_area, landuse_share_by_district, dominant_landuse

## Загрузка данных
districts = gpd.read_file("districts.geojson")
landuse = gpd.read_file("landuse.geojson")

## Расчёт площадей
landuse_with_area = calculate_landuse_area(landuse)

## Анализ долей по районам
shares = landuse_share_by_district(districts, landuse, "category")

## Определение доминирующей категории
dominant = dominant_landuse(districts, landuse, "category")

## Функциональность

- calculate_landuse_area() - расчет площади участков
- landuse_share_by_district() - доли категорий по районам
- dominant_landuse() - доминирующая категория для района

## Структура проекта
- `src/landuse_lib/__init__.py` - публичный API библиотеки
- `src/landuse_lib/exceptions.py` - пользовательские исключения
- `src/landuse_lib/core/landuse_analyzer.py` - основные функции анализа
- `src/landuse_lib/services/geo_processor.py` - геопространственные операции
- `src/landuse_lib/utils/validators.py` - валидация входных данных

## Исключения

Библиотека определяет следующие исключения:
- LandUseLibraryError - базовое исключение
- EmptyGeoDataFrameError - пустой GeoDataFrame
- CRSMismatchError - несовпадение систем координат
- InvalidColumnError - отсутствие колонки
- NoOverlapError - нет пространственного пересечения