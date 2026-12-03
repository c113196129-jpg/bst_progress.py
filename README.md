
# ==============================
# BST 測試程式
# ==============================

if __name__ == "__main__":

    bst = BSTProgress()

    # 新增讀書會成員
    bst.insert(30, "小明")
    bst.insert(80, "小華")
    bst.insert(50, "小美")
    bst.insert(20, "小陳")
    bst.insert(100, "小林")
    bst.insert(50, "小王")

    # 1. 顯示所有成員
    print("===== 所有成員閱讀進度 =====")
    bst.inorder()

    # 2. 查詢指定進度
    print("\n===== 查詢 50 頁的成員 =====")
    result = bst.search(50)

    if result:
        print("查詢結果：", result)
    else:
        print("找不到符合的成員")

    # 3. 查詢進度區間
    print("\n===== 查詢 30～80 頁 =====")
    results = bst.range_search(30, 80)

    for name, progress in results:
        print(f"{name}：{progress} 頁")
