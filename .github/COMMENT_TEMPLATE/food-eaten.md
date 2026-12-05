### 基本情報
| 項目 | 内容 |
| --- | :---: |
| 食べたもの | ${{ github.event.inputs.food }} |
| 味 | ${{ github.event.inputs.flavor || '—' }} |
| 分類 | ${{ github.event.inputs.category }} |
| 分量 | ${{ github.event.inputs.quantity }} ${{ github.event.inputs.unit }} |
| MIND スコア | ${{ github.event.inputs.score }} |

### 調味料
* ${{ github.event.inputs.seasonings1 || 'なし' }}
${{ if(github.event.inputs.seasonings2) }}
* ${{ github.event.inputs.seasonings2 }}
${{ endif }}
${{ if(github.event.inputs.seasonings3) }}
* ${{ github.event.inputs.seasonings3 }}
${{ endif }}
${{ if(github.event.inputs.seasonings4) }}
* ${{ github.event.inputs.seasonings4 }}
${{ endif }}
${{ if(github.event.inputs.seasonings5) }}
* ${{ github.event.inputs.seasonings5 }}
${{ endif }}
${{ if(github.event.inputs.seasonings6) }}
* ${{ github.event.inputs.seasonings6 }}
${{ endif }}

### 感想・その他
${{ github.event.inputs.impression || '特になし。' }}
