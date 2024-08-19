
```
export const RoomsList: FC = () => {
  const loaderRef = useRef(null);

  const { loading, data: rooms } = useRoomsInfinityScroll(loaderRef?.current);

  const skeletonArray = createIndexedArray(3);
  return (
    <Wrapper>
      <ErrorBoundary>
        <section
          className={styles["rooms-list"]}
          id="rooms-list"
          data-testid="rooms-list"
        >
          {rooms?.rooms.map((room) => <RoomCard key={room.id} room={room} />)}

          {loading && skeletonArray.map((el) => <RoomCardSkeleton key={el} />)}

          <div ref={loaderRef} />
        </section>
      </ErrorBoundary>
    </Wrapper>
  );
};

export const useRoomsInfinityScroll = (loader: HTMLDivElement | null) => {
  const { loading, data, error, fetchMore } = useQuery<RoomsResponce>(
    GET_ROOMS,
    {
      client,
      variables: {
        offset: 0,
        limit: 3,
      },
    },
  );

  useObserver(loader, !!(data?.rooms || []), () =>
    fetchMore({
      variables: {
        offset: data?.rooms.length,
        limit: 3,
      },
    }),
  );

  return { loading, data, error };
};

export const useObserver = (
  loader: HTMLDivElement | null,
  isActive: boolean,
  trigger: () => void,
) => {
  useEffect(() => {
    const observer = new IntersectionObserver((entries) => {
      const target = entries[0];

      if (target.isIntersecting && isActive) {
        trigger();
      }
    });

    if (loader) observer.observe(loader);

    return () => {
      if (loader) observer.unobserve(loader);
    };
  }, [isActive, loader, trigger]);
};
```

Данный код реализует бесконечный скролл для списка комнат (RoomsList) с использованием библиотеки Apollo Client и IntersectionObserver.

### Компоненты

RoomsList:

• Принимает реф loaderRef для отслеживания элемента, который будет запускать загрузку новых данных.
• Использован хук useRoomsInfinityScroll для управления загрузкой данных и состоянием загрузки.
• Рендерит список комнат (rooms.rooms.map) и скелетные элементы (skeletonArray.map) при загрузке.
• Использует компонент ErrorBoundary для обработки ошибок.

useRoomsInfinityScroll:

• Использует хук useQuery из Apollo Client для получения данных о комнатах.
• Использован хук useObserver для отслеживания видимости элемента загрузки и вызова функции fetchMore при пересечении элемента.
• Возвращает объект с состоянием загрузки (loading), данными (data) и ошибкой (error).

useObserver:

• Создаёт IntersectionObserver для отслеживания пересечения элемента loader с окном просмотра.
• При пересечении вызывает функцию trigger, которая запрашивает новые данные.
• Уничтожает IntersectionObserver при размонтировании компонента.

### Логика работы

1. Инициализация: Компонент RoomsList создаётся, useRoomsInfinityScroll выполняет запрос к серверу для получения первых 3 комнат.
2. Рендеринг: Отображаются первые 3 комнаты.
3. IntersectionObserver: Элемент загрузки (loader) отслеживается IntersectionObserver.
4. Прокрутка: При прокрутке страницы, когда элемент загрузки пересекается с окном просмотра, useObserver вызывает функцию trigger.
5. fetchMore: trigger вызывает fetchMore из Apollo Client с увеличенным offset для получения следующих 3 комнат.
6. Обновление данных: Полученные новые данные добавляются к уже отображаемым комнатам.
7. Рендеринг: Обновленный список комнат отображается на странице.

### Особенности

• Используется скелетный заполнитель (RoomCardSkeleton) для визуального отображения загрузки новых данных.
• Функция fetchMore используется для получения дополнительных данных, что позволяет избежать повторных запросов к серверу.
• IntersectionObserver обеспечивает оптимизацию загрузки данных, активируя загрузку только при пересечении элемента загрузки.
• Компонент ErrorBoundary обеспечивает обработку ошибок во время загрузки данных.

### Дополнительные сведения

• GET_ROOMS: Это GraphQL-запрос для получения данных о комнатах.
• client: Объект Apollo Client, используемый для взаимодействия с сервером.
• offset: Параметр для запроса, указывающий смещение от начала списка комнат.
• limit: Параметр для запроса, указывающий количество комнат, которое нужно получить.

## Рекомендации

• Оптимизация запросов: Оптимизируйте запросы к серверу, чтобы уменьшить количество передаваемых данных.
• Кэширование: Используйте кэширование для оптимизации запросов и улучшения производительности.
• Проверка ошибок: Проверьте ошибки во время загрузки данных и отобразите соответствующие сообщения пользователю.
• Адаптивная загрузка: Реализуйте адаптивную загрузку данных, изменяя количество загружаемых комнат в зависимости от ширины экрана.

В целом, данная реализация бесконечного скролла обеспечивает эффективную загрузку данных для списка комнат, повышая производительность приложения и улучшая пользовательский опыт.