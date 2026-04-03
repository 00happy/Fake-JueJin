interface ArticleCardProps {
  title: string;
  author: string;
  date: string;
  readCount: number;
  likeCount: number;
  tags: string[];
}

export default defineComponent({
  name: 'ArticleCard',
  props: {
    title: {
      type: String as PropType<string>,
      required: true
    },
    author: {
      type: String as PropType<string>,
      required: true
    },
    date: {
      type: String as PropType<string>,
      required: true
    },
    readCount: {
      type: Number as PropType<number>,
      required: true
    },
    likeCount: {
      type: Number as PropType<number>,
      required: true
    },
    tags: {
      type: Array as PropType<string[]>,
      required: true
    }
  },