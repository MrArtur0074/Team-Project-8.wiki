# Введение

Интерфейс проекта **Anonimo** разработан с использованием **React**, **Vite** и **TypeScript** для обеспечения гибкости, быстродействия и типобезопасности. Архитектура интерфейса разделена на несколько ключевых компонентов и слоев для улучшения масштабируемости, тестируемости и поддерживаемости. В проекте активно используется компонентный подход и управление состоянием через **React Context** и **Redux**.

## Структура проекта
```
/src
  /assets            # Статические файлы (изображения, иконки, шрифты)
  /components        # Переиспользуемые UI-компоненты
  /hooks             # Кастомные хуки
  /pages             # Страницы приложения
  /redux             # Redux-состояние (actions, reducers, store)
  /services          # Логика взаимодействия с API
  /styles            # Глобальные стили и темы
  /utils             # Вспомогательные функции и константы
  /types             # Типы и интерфейсы TypeScript
/public
  /index.html        # Основной HTML-шаблон
```

## Ключевые элементы архитектуры

### Компоненты

Компоненты делятся на два типа:
1. **Переиспользуемые компоненты** — UI-компоненты, которые могут использоваться в разных местах приложения (например, кнопки, формы, модальные окна).
2. **Контейнерные компоненты** — компоненты, которые управляют состоянием, обеспечивают связь с API и передают данные в более мелкие компоненты.

Пример **переиспользуемого** компонента:
```tsx
// src/components/Button.tsx
import React from 'react';
interface ButtonProps {
  onClick: () => void;
  children: React.ReactNode;
  disabled?: boolean;
}
const Button: React.FC<ButtonProps> = ({ onClick, children, disabled }) => {
  return (
    <button onClick={onClick} disabled={disabled} className="btn">
      {children}
    </button>
  );
};
export default Button;
```

Пример **контейнерного** компонента:
```tsx
// src/pages/UserList.tsx
import React, { useEffect, useState } from 'react';
import { getUsers } from '../services/userService';
import UserItem from '../components/UserItem';
const UserList: React.FC = () => {
  const [users, setUsers] = useState([]);
  useEffect(() => {
    getUsers().then(setUsers);
  }, []);
  return (
    <div>
      <h2>Users</h2>
      {users.map(user => (
        <UserItem key={user.id} user={user} />
      ))}
    </div>
  );
};
export default UserList;
```

### Hooks

Пример кастомного хука для получения списка пользователей:
```tsx
// src/hooks/useUsers.ts
import { useEffect, useState } from 'react';
import { getUsers } from '../services/userService';
const useUsers = () => {
  const [users, setUsers] = useState([]);
  useEffect(() => {
    getUsers().then(setUsers);
  }, []);
  return users;
};
export default useUsers;
```

## Redux

### Структура
```
/src/redux
  /actions         # Действия Redux
  /reducers        # Редьюсеры Redux
  /store           # Конфигурация Redux Store
  /types           # Типы для Redux
```

Пример **действия** для загрузки пользователей:
```tsx
// src/redux/actions/userActions.ts
import { Dispatch } from 'redux';
import { GET_USERS } from '../types';
export const fetchUsers = () => {
  return async (dispatch: Dispatch) => {
    const response = await fetch('/api/users');
    const data = await response.json();
    dispatch({
      type: GET_USERS,
      payload: data,
    });
  };
};
```

Пример **редьюсера**:
```tsx
// src/redux/reducers/userReducer.ts
import { GET_USERS } from '../types';
const initialState = {
  users: [],
};
const userReducer = (state = initialState, action: any) => {
  switch (action.type) {
    case GET_USERS:
      return { ...state, users: action.payload };
    default:
      return state;
  }
};
export default userReducer;
```

Пример **конфигурации Redux Store**:
```tsx
// src/redux/store.ts
import { createStore, applyMiddleware } from 'redux';
import { rootReducer } from './reducers';
import thunk from 'redux-thunk';
export const store = createStore(rootReducer, applyMiddleware(thunk));
```

## Services

Пример сервиса для получения пользователей:
```tsx
// src/services/userService.ts
import axios from 'axios';
export const getUsers = async () => {
  try {
    const response = await axios.get('/api/users');
    return response.data;
  } catch (error) {
    console.error('Error fetching users:', error);
    throw error;
  }
};
```

## Использование Context API

Пример контекста для текущего пользователя:
```tsx
// src/context/AuthContext.tsx
import React, { createContext, useContext, useState } from 'react';
interface AuthContextType {
  user: User | null;
  setUser: React.Dispatch<React.SetStateAction<User | null>>;
}
const AuthContext = createContext<AuthContextType | undefined>(undefined);
export const AuthProvider: React.FC = ({ children }) => {
  const [user, setUser] = useState<User | null>(null);
  return (
    <AuthContext.Provider value={{ user, setUser }}>
      {children}
    </AuthContext.Provider>
  );
};
export const useAuth = (): AuthContextType => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within an AuthProvider');
  }
  return context;
};
```

## Заключение

Архитектура интерфейса приложения **Anonimo** разделена на несколько слоев и компонентов, что позволяет легко масштабировать проект и поддерживать его. Ключевыми принципами разработки являются использование **компонентного подхода**, централизованное управление состоянием с помощью **Redux** и эффективное взаимодействие с сервером через **API-сервисы**.

