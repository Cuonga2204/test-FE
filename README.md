# TaskBoard — Frontend Test

Ứng dụng quản lý công việc nội bộ. Bài test tuyển dụng Frontend Developer.

## Tech stack

- **React 18 + TypeScript 5** (strict mode)
- **Ant Design 5** — UI components
- **Redux Toolkit 2** — state management (`createSlice` + `createSelector`)
- **Tailwind CSS 3** — layout & responsive
- **Vite 5** — build tool
- **React Router 6** — routing giữa trang Dashboard và Tasks (lý do dùng thêm: bài có 2 trang riêng biệt)
- **dayjs** — đi kèm Antd 5 cho DatePicker

## Cài đặt và chạy

```bash
npm install
npm run dev      # dev server tại http://localhost:5173
npm run build    # build production
npm run preview  # preview build
npm run type-check
```

## Cấu trúc thư mục

```
src/
  features/tasks/       # tasksSlice, selectors, mock data
  components/           # tag, form, modal dùng chung
  pages/                # DashboardPage, TasksPage
  store/                # configureStore + typed hooks
  types/                # Task interface, enums
  utils/                # debounce, helpers
```

## Tính năng đã implement

- [x] Setup Vite + React + TS strict + Tailwind + Antd + RTK
- [x] `tasksSlice` đầy đủ actions (`addTask`, `updateTask`, `deleteTask`, `deleteManyTasks`, `updateTaskStatus`, `setFilter`, `resetFilters`, `setPage`)
- [x] Selectors dùng `createSelector` (`selectAllTasks`, `selectFilteredTasks`, `selectPaginatedTasks`, `selectTaskStats`, `selectRecentTasks`)
- [x] Mock data 22 task
- [x] Dashboard: 4 thẻ Statistic, Progress theo status, 5 task gần nhất
- [ ] Bảng Task: list / sort / pagination / inline status
- [ ] Modal Add/Edit + Form validation
- [ ] Search debounce 300ms + filter status / priority / dateRange + reset
- [ ] Bulk delete + Confirm modal

## Ghi chú

Filter logic được đặt **trong selector** (`selectFilteredTasks`) đúng theo yêu cầu, không lọc trong component.
